// Online C compiler to run C program online
#include <stdio.h>

void sum_scores(int *ptr, int count) {
    // Base Case: Stop the recursion when all 10 scores have been processed.
    if (count == 0) {
        return;
    }
    
    int score;

    printf("Enter score for team %d (out of 10): ", 11 - count);
    scanf("%d", &score);
    
    *ptr += score;
    
      sum_scores(ptr, count - 1);
}

int main() {
    int tournament_total = 0; 
    int scores_to_enter = 10;
    
    printf("--- Tournament Score Calculator (Recursive Input) ---\n");
    printf ("Enter score for 10 teams:\n");
    
    // Pass the address (&tournament_total) to the recursive function.
   
    sum_scores(&tournament_total, scores_to_enter);
    
    printf("\nTotal aggregate score of all %d teams: %d points\n", scores_to_enter, tournament_total);
    
    return 0;
}
