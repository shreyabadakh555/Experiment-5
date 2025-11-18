# Experiment-5

#include <stdio.h>
#include <string.h>

int main() {
    char player1[50], team1[50];
    char player2[50], team2[50];
    char full1[100], full2[100];
    int cmp;

    // Input details for two cricket players
    printf("Enter first player's name: ");
    scanf("%s", player1);

    printf("Enter first player's team: ");
    scanf("%s", team1);

    printf("Enter second player's name: ");
    scanf("%s", player2);

    printf("Enter second player's team: ");
    scanf("%s", team2);

    // Copy player names to full info
    strcpy(full1, player1);
    strcpy(full2, player2);

    // Concatenate name and team
    strcat(full1, "_");
    strcat(full1, team1);

    strcat(full2, "_");
    strcat(full2, team2);

    // Compare player names
    cmp = strcmp(player1, player2);

    // Display results
    printf("\n--- Cricket Player Records ---\n");
    printf("Player 1 Info: %s\n", full1);
    printf("Player 2 Info: %s\n", full2);

    // Comparison
    if (cmp == 0)
        printf("Both players have the SAME name.\n");
    else if (cmp > 0)
        printf("%s comes AFTER %s alphabetically.\n", player1, player2);
    else
        printf("%s comes BEFORE %s alphabetically.\n", player1, player2);

    // Lengths
    printf("\nLength of Player 1 name: %d\n", strlen(player1));
    printf("Length of Player 2 name: %d\n", strlen(player2));

    printf("Length of full info (Player 1): %d\n", strlen(full1));
    printf("Length of full info (Player 2): %d\n", strlen(full2));

    return 0;
}


