This table documents where tasks in `revised_tasks_test.py` come from and what changes were made. All changes can be classified into these ones:
- Stronger phrasing: instructions were improved with more assertive language to minimize hallucination
- Updated action args: Action's kwargs were changed. Most of them consist of changing the `payment_id` to `None` for `update_reservation_baggages` actions that have `nonfree_baggages = 0`

| `revised_tasks_test.py` Task id | Modified from `tasks_test.py` Task id | Instructions changed | Action kwargs changed|
|----------|----------|----------|----------|
| 0    | 0  | ✅   | ❌ |
| 1    | 3  | ✅    | ✅  |
| 2    | 6  | ✅    | ❌  |
| 3    | 11  | ✅    | ❌  |
| 4    | 20  | ✅    | ❌  |
| 5    | 23  | ✅    | ✅  |
| 6    | 32  | ✅    | ❌  |
| 7    | 1  | ✅    | ❌  |
| 8    | 10  | ✅    | ❌  |
| 9    | 25  | ✅    | ✅  |
| 10    | 4  | ✅    | ✅  |
| 11   | 12  | ✅    | ❌  |
| 12    | 14  | ✅    | ✅  |
| 13    | 15  | ✅    | ❌  |
| 14    | 17  | ✅    | ❌  |
| 15    | 21  | ✅    | ❌  |
| 16    | 22  | ✅    | ✅  |
| 17    | 41  | ✅    | ❌  |
| 18    | 42  | ✅    | ❌  |
| 19    | 43  | ✅    | ❌  |
| 20    | 47  | ✅    | ❌  |
| 21    | 48  | ✅    | ❌  |
| 22    | 49  | ✅    | ❌  |
| 23    | 19  | ✅    | ✅  |
| 24    | 18  | ✅    | ❌  |
| 25    | 26  | ✅    | ❌  |
| 26    | 27  | ✅    | ✅  |