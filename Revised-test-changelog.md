This table documents where tasks in `revised_tasks_test.py` come from and what changes were made. All changes can be classified into these ones:
- Stronger phrasing: instructions were improved with more assertive language to minimize hallucination
- Updated action args: Action's kwargs were changed. Most of them consist of changing the `payment_id` to `None` for `update_reservation_baggages` actions that have `nonfree_baggages = 0`

| `revised_tasks_test.py` Task id | Modified from `tasks_test.py` Task id | Instructions changed | Action kwargs changed|
|----------|----------|----------|----------|
| 0    | 0  | ✅   | ❌ |
| 1    | 3  | NA   | NA |
| 2    | 6  | NA   | NA |
| 3    | 11  | NA   | NA |
| 4    | 20  | NA   | NA |
| 5    | 23  | NA   | NA |
| 6    | 32  | NA   | NA |
| 7    | 1  | NA   | NA |
| 8    | 10  | NA   | NA |
| 9    | 25  | NA   | NA |
| 10    | 4  | NA   | NA |
| 11   | 12  | NA   | NA |
| 12    | 14  | NA   | NA |
| 13    | 15  | NA   | NA |
| 14    | 17  | NA   | NA |
| 15    | 21  | NA   | NA |
| 16    | 22  | NA   | NA |
| 17    | 41  | NA   | NA |
| 18    | 42  | NA   | NA |
| 19    | 43  | NA   | NA |
| 20    | 47  | NA   | NA |
| 21    | 48  | NA   | NA |
| 22    | 49  | NA   | NA |
| 23    | 19  | NA   | NA |
| 24    | 18  | NA   | NA |
| 25    | 26  | NA   | NA |
| 26    | 27  | NA   | NA |