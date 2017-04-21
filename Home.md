// Example program
#include <iostream>
#include <string>

using namespace std;

class Stack{
    private:
        int size;
        int* arr;
        int top;
    public:
        Stack(int);
        ~Stack();
        void push(int);
        int pop();
        bool isEmpty();
        bool isFull();
};
Stack::Stack(int a){
    size = a;
    arr = new int[size];
    top = -1;
}
Stack::~Stack(){
    delete [] arr;
}
void Stack::push(int x){
    if(!isFull()){
        arr[++top] = x;
        return;
    }
    cout << "Stack is full! " << endl;
    return;
}
int Stack::pop(){
    if(!isEmpty()){
        return arr[top--];
    }
    cout << "Stack is empty " << endl;
}
bool Stack::isEmpty(){
    return (top == -1);
}
bool Stack::isFull(){
    return (top == size - 1);
}
int main()
{
    Stack* myStack = new Stack(10);
    myStack->push(12);
    myStack->push(13);
    myStack->push(14);
    myStack->push(15);
    myStack->push(16);
    
    /*while(!myStack->isEmpty()){
        cout << myStack->pop() << endl;
    }*/
    myStack->~Stack();
    cout << myStack->pop() << endl;
}
