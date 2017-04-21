#include <iostream>
#include <stdlib.h>

using namespace std;

class Node{
    int data;
    Node* next;
    
    public:
    Node(){};
    void setData(int);
    void setNext(Node*);
    int Data();
    Node* Next();
        
};
class List{
    Node* head;
    
    public:
    List(){head = NULL;};
    void append(int);
    void remove(int);
    void print();
};
void Node::setData(int new_data){
    data = new_data;
}
void Node::setNext(Node* new_next){
    next = new_next;
}
int Node::Data(){
    return data;
}
Node* Node::Next(){
    return next;
}
void List::append(int new_data){
    Node* new_node = new Node();
    new_node->setData(new_data);
    new_node->setNext(NULL);
    
    if(head == NULL){    //empty list
        head = new_node;
    }
    Node* temp = head;
    while(temp->Next() != NULL){
        temp = temp->Next();
    }
    temp->setNext(new_node);
}
void List::remove(int item){
    Node* temp = head;
    Node* prev = NULL;
    if(temp->Data() == item){
        head = NULL;
        free(temp);
    }
    while(temp->Next() != NULL){
        if(temp->Data() == item){
            prev->setNext(temp->Next());
        }
        prev = temp;
        temp = temp->Next();
    }
}
void List::print(){
    Node* temp = head;
    int count = 0;
    while(temp->Next() != NULL){
        cout << "temp-next: " << temp->Next() << endl;
        cout << temp->Data() << "--> ";
        temp = temp->Next();
        count++;
        if(count == 50){
            break;
        }
    }
}
int main() {
    List* myList = new List;
    myList->append(50);
    myList->print();
    
    return 0;
}