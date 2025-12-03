# Project-5
Rock paper scissors game
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int user, comp;

    printf("0 = Rock, 1 = Paper, 2 = Scissors\n");
    printf("Enter your choice: ");
    scanf("%d", &user);

    srand(time(0));
    comp = rand() % 3;

    printf("Computer chose: %d\n", comp);

    if (user == comp)
        printf("Draw!\n");
    else if ((user == 0 && comp == 2) ||
             (user == 1 && comp == 0) ||
             (user == 2 && comp == 1))
        printf("You Win!\n");
    else
        printf("You Lose!\n");

    return 0;
}
