# cpp-summer-2026
## day 1
## Fibonacci
#include <iostream>
using namespace std;
int main (){
	int n;
	cin >> n;
	long long F0 = 0;
	long long F1 = 1;
	long long F2 = 0;
	
	if(n == 0){
		cout << 0;
		return 0;
	}
	if( n == 1 || n == 2){
		cout << 1;
		return 0;
	}
	
	for(int i = 2; i <= n;i++){
		F2 = F1 + F0;
		F0 = F1;
		F1 = F2;
	}cout << F2;
	return 0;
}
