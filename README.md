# -Find-Minimum-Element
Write a function to find the minimum element in an array.   Input: [8, 3, 6, 2, 7]  Output: 2

#include <vector>
using namespace std;

int findMinElement(vector<int> arr) {
    int minValue = arr[0];
    for (int i = 1; i < arr.size(); i++) {
        if (arr[i] < minValue) {
            minValue = arr[i];
        }
    }
    return minValue;
}
