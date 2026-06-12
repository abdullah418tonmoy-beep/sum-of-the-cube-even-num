#include <stdio.h>

int main()
{
   float n,i=2,sum=0;

    printf("Enter a positive integer: ");
    scanf("%f", &n);

    
    while(i<=n)
    {
        sum=sum+(i*i*i);
        i+=2;
     
    }
       printf(" %f\n",sum);

    return 0;
}
