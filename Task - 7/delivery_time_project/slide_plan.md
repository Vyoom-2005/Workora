# Slide plan — Food Delivery Time Prediction

**Business question:** Should the delivery app show a machine-learning delivery-time estimate, and when should it show a wider time range or a caution?

**Decision owner:** Delivery operations/product manager.

1. **Question:** Can a model provide a more useful delivery-time estimate than one fixed average? Explain why the decision matters.
2. **Data:** 2,000 practice deliveries across five zones, 05 Jan 2026 to 28 Jun 2026; 53 weather and 40 traffic values missing.
3. **Main finding:** On 400 held-out deliveries, model error is 5.17 minutes versus 8.56 minutes for the simple average.
4. **Recommendation:** Show a wider range or caution for heavy rain OR Old City; error is 8.26 minutes versus 4.22 elsewhere.
5. **Limits:** Made-up data; only 94 records in the combined risk segment; restaurant wait time and road closures are absent.

**Leave out:** code, raw column names, unrelated charts and claims about real operations.
