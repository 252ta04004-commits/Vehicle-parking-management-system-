#include <stdio.h>

int main() {
    int totalSlots, occupiedSlots, availableSlots;

    printf("===== Vehicle Parking Management System =====\n");

    printf("Enter Total Parking Slots: ");
    scanf("%d", &totalSlots);

    printf("Enter Occupied Parking Slots: ");
    scanf("%d", &occupiedSlots);

    if (occupiedSlots > totalSlots) {
        printf("Invalid Input!\n");
    } else {
        availableSlots = totalSlots - occupiedSlots;

        printf("\n----- Parking Details -----\n");
        printf("Total Parking Slots : %d\n", totalSlots);
        printf("Occupied Slots      : %d\n", occupiedSlots);
        printf("Available Slots     : %d\n", availableSlots);

        if (availableSlots == 0)
            printf("Parking Status      : Parking Full\n");
        else
            printf("Parking Status      : Parking Available\n");
    }

    return 0;
}
