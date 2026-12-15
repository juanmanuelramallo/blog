---
layout: post
author: "Juan Manuel Ramallo"
title: "Five totals, one Rails query"
date: 2026-12-14
categories: software
tags: [software, ruby, rails]
permalink: /ruby/2026/12/14/five-totals-one-rails-query.html
description: "Replace four Active Record sums and a count with one aggregate pick, normalize empty totals, and test the query count."
excerpt: "A tidy Ruby hash does not combine SQL queries. Put related aggregates in one SELECT, then test that they stay there."
---

A monthly LLM usage dashboard needed three token totals, an estimated dollar cost, and a request count. The method looked harmless:

```ruby
scope = @customer.llm_usage_events.openrouter.in_month(date)

{
  prompt_tokens: scope.sum(:prompt_tokens),
  completion_tokens: scope.sum(:completion_tokens),
  total_tokens: scope.sum(:total_tokens),
  estimated_cost_usd: scope.sum(:estimated_cost_usd).to_d,
  request_count: scope.count
}
```

Four sums and a count: five SQL queries. Reusing the relation does not merge its terminal operations.
<!--more-->

## Put the aggregates in one SELECT

Replace the method with one `pick`, passing Arel aggregates instead of column names:

```ruby
# CustomerLlmBudget#usage
def usage(date = Date.current)
  events = LlmUsageEvent.arel_table
  prompt, completion, total, cost, count =
    @customer.llm_usage_events.openrouter.in_month(date).pick(
      events[:prompt_tokens].sum,
      events[:completion_tokens].sum,
      events[:total_tokens].sum,
      events[:estimated_cost_usd].sum,
      events[:id].count
    )

  {
    prompt_tokens: prompt.to_i,
    completion_tokens: completion.to_i,
    total_tokens: total.to_i,
    estimated_cost_usd: cost.to_d,
    request_count: count
  }
end
```

The customer, provider, and month filters stay intact. The database calculates all five aggregates in one query, without instantiating event records. Counting the non-null primary key counts the matching rows.

[`pick`](https://api.rubyonrails.org/classes/ActiveRecord/Calculations.html#method-i-pick) is effectively `limit(1).pluck(...).first`. Here, an ungrouped aggregate produces one result row; the limit does **not** restrict the input to one event.

Use an ungrouped, unordered relation without pagination or row-multiplying joins. This is not a drop-in replacement for every scope: existing ordering, grouping, offsets, and distinct semantics need separate attention.

## Keep the empty case and the money type

An ordinary month filter with no matches still produces an aggregate row: sums are `NULL`, count is zero. `to_i` and `to_d` restore the previous zero-valued result. Rails loads the decimal conversion; outside Rails, require `bigdecimal/util`. An explicit `none` relation is different: it can skip SQL and make `pick` return `nil`.

The cost column here is `decimal(12, 8)`. Keep its Ruby result as `BigDecimal`; do not route it through `to_f`. This preserves the API's decimal type, **not a guarantee of exact database arithmetic**. [SQLite can accumulate `SUM` using floating point](https://www.sqlite.org/lang_aggfunc.html#sumunc). If exact monetary accumulation is required, choose an appropriate integer-unit representation or an exact numeric database type, and test on that database.

## Test the query count, not just the totals

In the existing Rails model test, `setup` creates an otherwise empty `@customer`. Keep inserts outside the counted block:

```ruby
test "monthly totals use one aggregate query" do
  month = Date.new(2026, 12, 1)
  [Time.utc(2026, 12, 1), Time.utc(2026, 12, 31)].each do |at|
    @customer.llm_usage_events.create!(
      model: "test", occurred_at: at,
      prompt_tokens: 5, completion_tokens: 3, total_tokens: 8,
      estimated_cost_usd: "0.01234567"
    )
  end

  LlmUsageEvent.uncached do
    assert_queries_count(1) do
      totals = CustomerLlmBudget.new(@customer).usage(month)
      assert_equal({
        prompt_tokens: 10, completion_tokens: 6, total_tokens: 16,
        estimated_cost_usd: BigDecimal("0.02469134"), request_count: 2
      }, totals)
      assert_instance_of BigDecimal, totals[:estimated_cost_usd]
    end
  end
end
```

[`assert_queries_count`](https://api.rubyonrails.org/classes/ActiveRecord/Assertions/QueryAssertions.html#method-i-assert_queries_count) is available in the Rails 8.1 test setup used here. Also cover the empty month, UTC boundaries, other customers, and excluded providers.

Finally, reuse the result in the view. Calling separate spend, ratio, and limit helpers can repeat the work you just removed. The one-query contract belongs to this totals method, **not the whole page**; reservations and other dashboard data still have their own queries.

This example is adapted from a Fulano refactor. Checked in an isolated in-memory database with Rails 8.1.4.1 and the SQLite3 adapter: five queries before, one after, matching totals. No page-load speedup is claimed.

**A tidy hash is not a query plan. Test both.**
