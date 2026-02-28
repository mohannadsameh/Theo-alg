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


//(2)  Print from N to 1 //

#include<iostream>
using namespace std;

void print(int n){
    if(n == 0) return;
    cout << n;
    if(n > 1) cout << " ";
    print(n - 1);
}

int main(){
    int n;
    cin >> n;
    print(n);
    return 0;
}





