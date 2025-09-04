# Multiplication-table

#include <stdio.h>
int main() {
  
  int n;
  printf("enter number:");
  scanf("%d", &n);

  printf("Multiplication table for %d\n");
  
  
  for(int i=1; i<=10 ; i=i+1){
    
    
    printf("%d*%d = %d\n",n,i ,n*i);
  }
}
