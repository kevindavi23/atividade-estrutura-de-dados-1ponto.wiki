
#include<iostream>
#include<string>
using namespace std;

struct Aluno {
    string nome;
    int idade;
    Aluno *next;
    Aluno *prev;
};

void inserirAluno(Aluno *&head, string nome, int idade) {
    Aluno *novoAluno = new Aluno;
    novoAluno->nome = nome;
    novoAluno->idade = idade;
    novoAluno->next = NULL;
    novoAluno->prev = NULL;

    if (head == NULL) {
        head = novoAluno;
        return;
    }

    Aluno *aux = head;
    while (aux->next != NULL) {
        aux = aux->next;
    }

    aux->next = novoAluno;
    novoAluno->prev = aux;
}

void printList(Aluno *head) {
    if (head == NULL) {
        cout << "Lista vazia, nenhum aluno cadastrado" << endl;
        return;
    }

    Aluno *p = head;
    int posicao = 0;

    cout << "\n--- Lista de alunos ---" << endl;
    while (p != NULL) {
        cout << posicao << " - Nome: " << p->nome << " | Idade: " << p->idade << endl;
        p = p->next;
        posicao++;
    }
}

int tamanho(Aluno *head) {
    int cont = 0;
    Aluno *aux = head;

    while (aux != NULL) {
        cont++;
        aux = aux->next;
    }

    return cont;
}

void buscar(Aluno *head, string nome) {
    Aluno *aux = head;

    while (aux != NULL) {
        if (aux->nome == nome) {
            cout << "Aluno encontrado - Nome: " << aux->nome << " | Idade: " << aux->idade << endl;
            return;
        }
        aux = aux->next;
    }

    cout << "Aluno " << nome << " nao encontrado" << endl;
}

void removerAluno(Aluno *&head, string nome) {
    if (head == NULL) {
        cout << "Lista vazia, nada para deletar" << endl;
        return;
    }

    Aluno *temp = head;
    while (temp != NULL) {
        if (temp->nome == nome) {
            if (temp->prev != NULL) {
                temp->prev->next = temp->next;
            } else {
                head = temp->next;
            }

            if (temp->next != NULL) {
                temp->next->prev = temp->prev;
            }

            delete temp;
            cout << "Aluno " << nome << " removido" << endl;
            return;
        }
        temp = temp->next;
    }

    cout << "Aluno " << nome << " nao encontrado" << endl;
}

int main() {
    Aluno *head = NULL;
    int opcao;
    string nome;
    int idade;

    do {
        cout << "\n===== Cadastro de Alunos =====" << endl;
        cout << "1 - Inserir aluno" << endl;
        cout << "2 - Imprimir lista" << endl;
        cout << "3 - Quantidade de alunos" << endl;
        cout << "4 - Buscar aluno pelo nome" << endl;
        cout << "5 - Remover aluno" << endl;
        cout << "0 - Sair" << endl;
        cout << "Opcao: ";
        cin >> opcao;

        switch (opcao) {
            case 1:
                cout << "Nome: ";
                cin >> nome;
                cout << "Idade: ";
                cin >> idade;
                inserirAluno(head, nome, idade);
                cout << "Aluno " << nome << " cadastrado" << endl;
                break;

            case 2:
                printList(head);
                break;

            case 3:
                cout << "Quantidade de alunos: " << tamanho(head) << endl;
                break;

            case 4:
                cout << "Nome para buscar: ";
                cin >> nome;
                buscar(head, nome);
                break;

            case 5:
                cout << "Nome para remover: ";
                cin >> nome;
                removerAluno(head, nome);
                break;

            case 0:
                cout << "Encerrando..." << endl;
                break;

            default:
                cout << "Opcao invalida" << endl;
        }
    } while (opcao != 0);

    return 0;
}