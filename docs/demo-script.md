# Demo Video Script (25 minutes, timed)

Six screens, in the order a revenue manager would use them on a Monday
morning. Every number below is from the executed, logged runs --- the same
registry the tests pin. Measured model run times on the reference laptop:
M1 ~280 ms, M2 ~219 ms, M4 ~224 ms, M5 ~172 ms, M3 ~1.3 s. Click, wait a
beat, then talk through the result while it lands.

## Screen 1: Dashboard --- Intelligence (4 min)

1. Open the Dashboard (H1 resort selected). Read the four KPI cards out
   loud: RevPAR EUR 77.71, ADR EUR 96.60, occupancy 80.5%, cancellation
   rate 30.7% --- no year-on-year deltas are shown; the cards are window totals.
2. Point at the period chip: every figure on this page is computed over the
   same canonical 26-month window (Jul 2015 -- Aug 2017) --- the report,
   the app, and the tests share one window, so they can never disagree.
3. Walk the analytic panels left to right: monthly revenue/ADR (the summer
   peaks), revenue by segment (Online TA 43%, Offline TA/TO 27%, Direct
   21%), the twelve-month scorecard (August 96.5% occupancy vs January
   45.1%), weekday occupancy, group-vs-non-group revenue share by month, and
   booking lead times (H1 groups book ~162 days out vs 12 for Direct;
   the ordering is a proxy, not universal: H2 kept Groups 79 < Offline TA 86).
4. End on the "Decide next" cards: this is the intelligence phase feeding
   the decision screens that follow.

## Screen 2: Forecast --- Design (4 min)

1. Open Forecast. Defaults: H1, 28-day horizon, method "Recommended
   (backtest winner)". Click Run --- ~280 ms.
2. Read the headline: 4,827 room-nights forecast for the next four weeks;
   the chart shows the actual nights leading into the forecast window.
3. Show the rolling-backtest table: Holt--Winters wins at H1 (MAE 17.68),
   and say why the app's "auto" reads the winner from the stored backtest
   instead of assuming the fancier method. Flip the method selector to
   "Weekly pattern (naive)" and re-run to show the comparison the manager can
   make on their own data.

## Screen 3: What-if --- Choice (9 min, four tabs)

**M2 group decision (3 min).**
1. Open the What-if screen, Group decision tab. Defaults are the demo
   scenario: 25 rooms, 3 nights, arrival 15 Aug 2016, EUR 100.
2. Note the live benchmark context next to the rate input: "Your normal
   rate: EUR 177" (the August rate) --- the manager never types blind.
3. Click Run (~219 ms): verdict REJECT, expected loss EUR 1,017 against
   keeping the rooms for non-group guests, breakeven EUR 113.56, protection
   level y* = 180.1 as context (6.9 unprotected rooms). Explain in one
   sentence why the block fails: the offer is EUR 13.56 below the
   breakeven, and only 6.9 rooms are unprotected, fewer than the 25
   requested --- both criteria agree.
4. Raise the rate to EUR 115 (above breakeven) and re-run: ACCEPT ---
   the same tool shows the boundary, not just the verdict.

**M4 overbooking (2 min).**
1. Overbooking tab, month August, cut-off 7 days, walk cost 1.5x ADR.
   Click Run (~224 ms): booking limit B* = 193 against capacity 187 ---
   accept 6 more bookings than rooms, because a few percent of
   on-the-books bookings cancel after the cut-off (show-up runs 88-97% by
   hotel and month).
2. Mention the replay evidence behind the number: +3.4% revenue at H1
   with zero walked guests over 427 nights.

**M5 pricing (2 min).**
1. Pricing tab, January, elasticity -0.8, target +20% RevPAR. Click
   Run (~172 ms): required ADR EUR 140.49 (+148.8%).
2. Show the tornado: with milder elasticity (-0.64) the required rate
   falls; with more elastic demand (-0.96) there is no finite solution ---
   the honest treatment of the assumption the model cannot estimate.

**M3 allocation (2 min).**
1. Allocation tab: the preset week (12--17 Sep 2016) with four competing
   offers. Click Run (~1.3 s --- the only LP solve in the demo; say so).
   H1: offers 1 and 3 accepted, 2 and 4 rejected, revenue EUR 107,918, bid
   prices EUR 84.50 (A) and 89.56 (D) on four nights.
2. The reference week (Jan 9--15, 2017, the golden test) gives 2 of 4
   accepted, optimal revenue EUR 33,332,
   and no bid prices: January demand (75--95 rooms a night) never fills the
   187 rooms, so no room is scarce. The two B offers are capacity-infeasible
   at K_B = 1 (L has K_L = 0), so their rates never enter the decision ---
   this is not a "below opportunity cost" story. For a week with scarcity,
   switch to H2, 7--13 Aug (S4): bid prices appear on the three full
   nights.

## Screen 4: Run history --- Implementation review (3 min)

1. Open Run history. Every run from the demo so far is in the log ---
   filter by model, show parameters and headline KPI per row.
2. Select the M2 default REJECT run and the M2 EUR-115 ACCEPT run:
   side-by-side comparison of their parameters and headline KPIs --- the
   audit trail that closes Simon's loop. (Select any two runs of the same
   model for the comparison view.)

## Screen 5: Model catalog (2 min)

1. Open the Models screen: the registry's directory as cards --- one per
   model: identifier, purpose (the business question), classification,
   method, version, assumptions, and limitations.
2. Read M2's card end to end: its purpose ("A group offers rooms at a
   discount -- accept or reject?"), its assumptions (discounted demand
   arrives first; D_H normal), and its limitation (two-class,
   single-property). This is the MBMS directory's display duty, met by
   the interface itself --- the same rows the registry validates
   against.

## Screen 6: OLAP explorer (3 min)

1. Open the OLAP explorer. Four tabs, four classical operations on the
   same star schema: Roll-up (month -> quarter -> year, switch the
   measure revenue / room-nights / ADR), Drill-down (a month decomposed
   by market segment), Slice (one segment across months --- pick
   "Groups" and show its share of property revenue), Dice (hotel x
   month x year with the room-type x month cross-tab).
2. Close the loop: the same warehouse the dashboard reads, queried the
   OLAP way --- analysis, not just reporting.

## Close (1 min)

Six screens, five models, one registry: every number the manager just saw
was produced by the same validated pipeline the tests pin (71 tests,
golden numbers), logged with its full parameters, and traceable to the
assumptions on the catalog cards. The DSS supports the decision; it does
not make it.
