#include <stdio.h>


int Length(char str[ ]) {
    int count;
    for (count = 0; str[count] != '\0'; count++);
    return count;
}


int Compare(char s1[], char s2[]) {
    int len1 = Length(s1);
    int len2 = Length(s2);


    if (len1 != len2) {
        return 1;
    }


    for (int i = 0; i < len1; i++) {
        if (s1[i] != s2[i])
            return 1;
    }
    return 0;
}


int main() {
    char systemBarcode[50] = "bar07989";
    char userBarcode[50];


    printf("Enter your ticket barcode: ");
    scanf("%s", userBarcode);


    int  lensystem  = Length(systemBarcode);
    int lenUser = Length(userBarcode);


    if (lenUser <  lensystem ) {
        printf("\nBarcode too short by %d character(s)\n", lensystem - lenUser);
    } else if (lenUser > lensystem)  {
        printf("\nBarcode too long by %d character(s)\n", lenUser -  lensystem );
    }


    if (lenUser ==  lensystem ) {
        if (Compare(systemBarcode, userBarcode) == 0) {
            printf("Ticket Verified: System BARCODE\n");
        } else {
            printf("Ticket Rejected: INVALID BARCODE\n");
        }
    } else {
        printf("Ticket Rejected: INVALID BARCODE\n");
    }


    return 0;
}
