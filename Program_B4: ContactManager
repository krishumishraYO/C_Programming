#include <stdio.h>
#define MAX_SCREEN_WIDTH 20

int main(void) {
    char firstName[50], lastName[50], fullName[105];
    int i = 0, j = 0, length = 0;

    // Input first and last names
    printf("Enter First Name: ");
    scanf("%49s", firstName);
    printf("Enter Last Name: ");
    scanf("%49s", lastName);

    // 1. Copy firstName into fullName manually
    while (firstName[i] != '\0') {
        fullName[length] = firstName[i];
        i++;
        length++;
    }

    // 2. Add a space separator between first and last name
    fullName[length] = ' ';
    length++;

    // 3. Append lastName into fullName manually
    while (lastName[j] != '\0') {
        fullName[length] = lastName[j];
        j++;
        length++;
    }

    // 4. Terminate fullName with the null character '\0'
    fullName[length] = '\0';

    // Display contact details and screen fit check
    printf("\n--- Contact Display ---\n");
    printf("Full Name   : %s\n", fullName);
    printf("Name Length : %d characters\n", length);

    if (length <= MAX_SCREEN_WIDTH) {
        printf("Screen Fit  : FITS on screen (Max %d chars).\n", MAX_SCREEN_WIDTH);
    } else {
        printf("Screen Fit  : EXCEEDS screen width by %d character(s).\n", length - MAX_SCREEN_WIDTH);
    }

    return 0;
}
