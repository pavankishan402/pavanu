# pavanu
PERT and CPM
# PERT Program

def pert_expected_time(O, M, P):
    return (O + 4*M + P) / 6

O = float(input("Enter Optimistic Time (O): "))
M = float(input("Enter Most Likely Time (M): "))
P = float(input("Enter Pessimistic Time (P): "))

TE = pert_expected_time(O, M, P)

print("Expected Time (PERT) =", round(TE, 2), "days")
#  CPM Program

activities = {
    "A": 3,
    "B": 4,
    "C": 2,
    "D": 5
}

critical_path = ["A", "B", "D"]

total_duration = 0

for activity in critical_path:
    total_duration += activities[activity]

print("Critical Path:", " -> ".join(critical_path))
print("Total Project Duration =", total_duration, "days")
