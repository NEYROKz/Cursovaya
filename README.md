# Курсовая работа: Сортировки

Ниже представлен исходный код программы на C++:

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <cmath>
#include <math.h>
#include <time.h>
#include <stdexcept>
#include <fstream>
#include <utility>

using namespace std;

const int N = 1000;

void best_case(int* a, int n)
{
    for (int i = 0; i < n; i++)
    {
        a[i] = i + 1;
    }
}

void worst_case(int* a, int n)
{
    for (int i = 0; i < n; i++)
    {
        a[i] = n - i;
    }
}

void average_case(int* a, int n)
{
    for (int i = 0; i < n; i++)
    {
        a[i] = rand() % (n * 10);
    }
}

unsigned long long bubble_sort(int* a, int n) {
    unsigned long long op_counter = 0;
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            op_counter++;
            if (a[j] > a[j + 1]) {
                swap(a[j], a[j + 1]);
            }
        }
    }
    return op_counter;
}

unsigned long long quickSortHelper(int arr[], int left, int right)
{
    unsigned long long op_counter = 0;
    int i = left;
    int j = right;

   
    int pivot = arr[left + (right - left) / 2];


    while (i <= j) {
        while (arr[i] < pivot) i++;
        op_counter++;
        while (arr[j] > pivot) j--;
        op_counter++;
        if (i <= j) {
            swap(arr[i], arr[j]);
            i++;
            j--;
        }
    }

    if (left < j) op_counter += quickSortHelper(arr, left, j);
    if (i < right) op_counter += quickSortHelper(arr, i, right);

    return op_counter;
}


unsigned long long quick_sort(int arr[], int n) {
    if (n > 1) return quickSortHelper(arr, 0, n - 1);
    return 0;
}

void is_sorted(int* a, int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        if (a[i] > a[i + 1]) throw runtime_error("Array is not sorted");
    }
}


void add_to_file(unsigned long long bubble_ops, unsigned long long quick_ops, int n, string type, ofstream& file)
{
    file << type << ";" << n << ";" << bubble_ops << ";" << quick_ops << ";\n";
}

int main()
{
    setlocale(LC_ALL, "Ru");
    srand(34);
    
    ofstream file("results.csv");
    file << "type;size;bubble;quick\n";

    int a_lengths[] = { 100, 1000, 3500, 5000, 7500, 10000 };
    int num_sizes = 6;

    for (int i = 0; i < num_sizes; i++)
    {
        int n = a_lengths[i];

        int* arr = new int[n];
        int* arr2 = new int[n];

        unsigned long long b_ops = 0;
        unsigned long long q_ops = 0;

        unsigned long long sum_b = 0, sum_q = 0;
        for (int j = 0; j < N; j++)
        {
            average_case(arr, n);
            for (int k = 0; k < n; k++)
            {
                arr2[k] = arr[k];
            }
            sum_b += bubble_sort(arr, n);
            sum_q += quick_sort(arr2, n);

            is_sorted(arr, n);
            is_sorted(arr2, n);
        }
        b_ops = sum_b / N;
        q_ops = sum_q / N;
        add_to_file(b_ops, q_ops, n, "average", file);

        best_case(arr, n);
        for (int k = 0; k < n; k++)
        {
            arr2[k] = arr[k];
        }

        b_ops = bubble_sort(arr, n);
        q_ops = quick_sort(arr2, n);

        is_sorted(arr, n);
        is_sorted(arr2, n);
        add_to_file(b_ops, q_ops, n, "best", file);

        worst_case(arr, n);
        for (int k = 0; k < n; k++)
        {
            arr2[k] = arr[k];
        }

        b_ops = bubble_sort(arr, n);
        q_ops = quick_sort(arr2, n);

        is_sorted(arr, n);
        is_sorted(arr2, n);
        add_to_file(b_ops, q_ops, n, "worst", file);

        delete[] arr;
        delete[] arr2;
    }

    file.close();
    cout << "Готово!";
    return 0;
}
```
