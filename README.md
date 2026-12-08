
#include <stdio.h>

int main() {
    int V[12] = {4, 1, 6, 3, 8, 1, 6, 2, 8, 1, 5, 7};
    int V1[12], V2[12];
    int n = 12;
    int i, j, temp;
    int sum = 0, max, min;
    int count, found = 0, value;
    float average;

    // 1. Read and display vector V
    printf("Vector V: ");
    for (i = 0; i < n; i++) {
        printf("%d ", V[i]);
    }

    // 2. Calculate sum and average
    for (i = 0; i < n; i++) {
        sum = sum + V[i];
    }

    average = (float)sum / n;

    printf("\nSum = %d", sum);
    printf("\nAverage = %.2f\n", average);

    // 3. Find maximum and minimum
    max = V[0];
    min = V[0];

    for (i = 1; i < n; i++) {
        if (V[i] > max)
            max = V[i];

        if (V[i] < min)
            min = V[i];
    }

    printf("Maximum = %d\n", max);
    printf("Minimum = %d\n", min);

    // 4. Search for a value n
    printf("Enter a value to search: ");
    scanf("%d", &value);

    for (i = 0; i < n; i++) {
        if (V[i] == value) {
            printf("Found at position %d\n", i + 1);
            found = 1;
        }
    }

    if (found == 0) {
        printf("Value not found\n");
    }

    // 5. Count occurrences of each element
    printf("\nOccurrences:\n");

    for (i = 0; i < n; i++) {
        count = 0;

        // Check if the element appeared before
        for (j = 0; j < i; j++) {
            if (V[i] == V[j])
                break;
        }

        if (j == i) {
            for (j = 0; j < n; j++) {
                if (V[i] == V[j])
                    count++;
            }

            printf("%d appears %d times\n", V[i], count);
        }
    }

    // 6. Copy V into V1
    for (i = 0; i < n; i++) {
        V1[i] = V[i];
    }

    // Sort V1 in ascending order
    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - 1 - i; j++) {
            if (V1[j] > V1[j + 1]) {
                temp = V1[j];
                V1[j] = V1[j + 1];
                V1[j + 1] = temp;
            }
        }
    }

    printf("\nV1 in ascending order: ");
    for (i = 0; i < n; i++) {
        printf("%d ", V1[i]);
    }

    // 7. Reverse V into V2
    for (i = 0; i < n; i++) {
        V2[i] = V[n - 1 - i];
    }

    printf("\nV2 in reverse order: ");
    for (i = 0; i < n; i++) {
        printf("%d ", V2[i]);
    }

    return 0;
}
