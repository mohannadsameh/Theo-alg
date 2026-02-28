# Theo-alg
1st repository

//(1) Print from 1 to N//

#include<iostream>
using namespace std;

void print(int n){
    if(n == 0) return;
    print(n - 1);
    cout << n << "\n";
}

int main(){
    int n;
    cin >> n;
    print(n);
    return 0;
}






