# Desafio-Detective-Quest
// detective.c
// Mini-sistema: árvore binária (mansão), BST (pistas) e tabela hash (pista->suspeito)
// Resumido e em português

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAXN 64
#define HASH_SIZE 101

/* ------------------ Árvore binária: Mapa da mansão ------------------ */
typedef struct Room {
    char nome[MAXN];
    struct Room *esq;   // corredor/esquerda
    struct Room *dir;   // corredor/direita
    struct Room *pai;
} Room;

Room* criar_room(const char *nome) {
    Room *r = malloc(sizeof(Room));
    strncpy(r->nome, nome, MAXN-1); r->nome[MAXN-1]=0;
    r->esq = r->dir = r->pai = NULL;
    return r;
}

/* Insere numa posição (esq ou dir) de um nó existente:
   se lado == 'L' insere em esq, se 'R' em dir. Retorna 1 sucesso, 0 falha. */
int inserir_room(Room *pai, const char *nome, char lado) {
    if (!pai) return 0;
    if (lado == 'L') {
        if (pai->esq) return 0;
        Room *n = criar_room(nome); n->pai = pai; pai->esq = n; return 1;
    } else if (lado == 'R') {
        if (pai->dir) return 0;
        Room *n = criar_room(nome); n->pai = pai; pai->dir = n; return 1;
    }
    return 0;
}

/* Mostra subárvore (pré-ordem) para visualizar mapa */
void mostrar_mapa(Room *r, int nivel) {
    if (!r) return;
    for (int i=0;i<nivel;i++) printf("  ");
    printf("- %s\n", r->nome);
    mostrar_mapa(r->esq, nivel+1);
    mostrar_mapa(r->dir, nivel+1);
}

/* --------------- BST para pistas (strings) --------------- */
typedef struct Node {
    char chave[MAXN]; // pista
    struct Node *esq, *dir;
} Node;

Node* criar_node(const char *s) {
    Node *n = malloc(sizeof(Node));
    strncpy(n->chave, s, MAXN-1); n->chave[MAXN-1]=0;
    n->esq = n->dir = NULL;
    return n;
}

Node* inserir_bst(Node *root, const char *s) {
    if (!root) return criar_node(s);
    int cmp = strcmp(s, root->chave);
    if (cmp < 0) root->esq = inserir_bst(root->esq, s);
    else if (cmp > 0) root->dir = inserir_bst(root->dir, s);
    // duplicatas ignoradas
    return root;
}

Node* buscar_bst(Node *root, const char *s) {
    if (!root) return NULL;
    int cmp = strcmp(s, root->chave);
    if (cmp == 0) return root;
    if (cmp < 0) return buscar_bst(root->esq, s);
    return buscar_bst(root->dir, s);
}

Node* minimo(Node *r) {
    if (!r) return NULL;
    while (r->esq) r = r->esq;
    return r;
}

Node* remover_bst(Node *root, const char *s) {
    if (!root) return NULL;
    int cmp = strcmp(s, root->chave);
    if (cmp < 0) root->esq = remover_bst(root->esq, s);
    else if (cmp > 0) root->dir = remover_bst(root->dir, s);
    else {
        if (!root->esq) { Node *r = root->dir; free(root); return r; }
        if (!root->dir) { Node *r = root->esq; free(root); return r; }
        Node *m = minimo(root->dir);
        strncpy(root->chave, m->chave, MAXN);
        root->dir = remover_bst(root->dir, m->chave);
    }
    return root;
}

void inorder(Node *r) {
    if (!r) return;
    inorder(r->esq);
    printf("  - %s\n", r->chave);
    inorder(r->dir);
}

/* --------------- Tabela Hash (cadeia) para associar pista -> suspeito --------------- */
typedef struct Pair {
    char pista[MAXN];
    char suspeito[MAXN];
    struct Pair *next;
} Pair;

Pair* hash_table[HASH_SIZE];

unsigned long hash_str(const char *s) {
    unsigned long h = 5381;
    while (*s) h = ((h << 5) + h) + (unsigned char)*(s++); // djb2
    return h % HASH_SIZE;
}

void init_hash() { for (int i=0;i<HASH_SIZE;i++) hash_table[i]=NULL; }

void associar_suspeito(const char *pista, const char *suspeito) {
    unsigned long h = hash_str(pista);
    Pair *cur = hash_table[h];
    while (cur) {
        if (strcmp(cur->pista, pista) == 0) {
            strncpy(cur->suspeito, suspeito, MAXN-1); cur->suspeito[MAXN-1]=0;
            return;
        }
        cur = cur->next;
    }
    Pair *np = malloc(sizeof(Pair));
    strncpy(np->pista, pista, MAXN-1); np->pista[MAXN-1]=0;
    strncpy(np->suspeito, suspeito, MAXN-1); np->suspeito[MAXN-1]=0;
    np->next = hash_table[h];
    hash_table[h] = np;
}

char* buscar_suspeito(const char *pista) {
    unsigned long h = hash_str(pista);
    Pair *cur = hash_table[h];
    while (cur) {
        if (strcmp(cur->pista, pista) == 0) return cur->suspeito;
        cur = cur->next;
    }
    return NULL;
}

void remover_associacao(const char *pista) {
    unsigned long h = hash_str(pista);
    Pair *cur = hash_table[h], *prev = NULL;
    while (cur) {
        if (strcmp(cur->pista, pista) == 0) {
            if (prev) prev->next = cur->next; else hash_table[h] = cur->next;
            free(cur); return;
        }
        prev = cur; cur = cur->next;
    }
}

void mostrar_hash() {
    printf("\n--- Associações (pista -> suspeito) ---\n");
    for (int i=0;i<HASH_SIZE;i++) {
        Pair *p = hash_table[i];
        while (p) {
            printf("  %s -> %s\n", p->pista, p->suspeito);
            p = p->next;
        }
    }
}

/* --------------- Funções utilitárias e menu --------------- */

void limpar_string(char *s) {
    while (*s && *s != '\n') s++; if (*s=='\n') *s=0;
}

/* Procura room por nome (varredura pré-ordem) */
Room* find_room(Room *r, const char *nome) {
    if (!r) return NULL;
    if (strcmp(r->nome, nome) == 0) return r;
    Room *t = find_room(r->esq, nome);
    if (t) return t;
    return find_room(r->dir, nome);
}

/* Liberar memórias */
void free_room(Room *r) {
    if (!r) return;
    free_room(r->esq); free_room(r->dir); free(r);
}
void free_bst(Node *n) { if(!n) return; free_bst(n->esq); free_bst(n->dir); free(n); }
void free_hash() {
    for (int i=0;i<HASH_SIZE;i++) { Pair *p = hash_table[i]; while (p) { Pair *t = p->next; free(p); p=t; } }
}

/* Menu resumido */
int main() {
    Room *mansao = criar_room("Entrada");
    Room *pos = mansao; // posição do detetive atual
    Node *pistas = NULL;
    init_hash();

    int opt;
    char s1[MAXN], s2[MAXN], lado;
    printf("Sistema resumido: Mansão (árvore), Pistas (BST) e Hash (associações)\n");

    do {
        printf("\n--- MENU ---\n");
        printf("1 Inserir cômodo filho (de onde estiver) [L/R]\n");
        printf("2 Mostrar mapa da mansão\n");
        printf("3 Ir para cômodo (nome)\n");
        printf("4 Inserir pista (BST)\n");
        printf("5 Buscar/remover pista (BST)\n");
        printf("6 Listar pistas (ordenado)\n");
        printf("7 Associar pista->suspeito (hash)\n");
        printf("8 Buscar suspeito por pista (hash)\n");
        printf("9 Mostrar associações (hash)\n");
        printf("0 Sair\nEscolha: ");
        if (scanf("%d", &opt) != 1) break;
        getchar(); // limpa \n

        switch(opt) {
            case 1:
                printf("Nome do novo cômodo: "); fgets(s1, MAXN, stdin); limpar_string(s1);
                printf("L ou R? "); scanf("%c", &lado); getchar();
                if (inserir_room(pos, s1, (lado=='L'||lado=='l')?'L':'R'))
                    printf("Cômodo inserido como %c de %s\n", (lado=='L'||lado=='l')?'L':'R', pos->nome);
                else printf("Falha: posição ocupada ou inválida.\n");
                break;

            case 2:
                printf("\nMapa da mansão:\n"); mostrar_mapa(mansao,0);
                break;

            case 3:
                printf("Nome do cômodo destino: "); fgets(s1, MAXN, stdin); limpar_string(s1);
                {
                    Room *r = find_room(mansao, s1);
                    if (r) { pos = r; printf("Agora em: %s\n", pos->nome); }
                    else printf("Cômodo não encontrado.\n");
                }
                break;

            case 4:
                printf("Texto da pista (único): "); fgets(s1, MAXN, stdin); limpar_string(s1);
                pistas = inserir_bst(pistas, s1);
                printf("Pista inserida.\n");
                break;

            case 5:
                printf("Buscar (B) ou Remover (R)? "); scanf("%c", &lado); getchar();
                printf("Texto da pista: "); fgets(s1, MAXN, stdin); limpar_string(s1);
                if (lado=='B' || lado=='b') {
                    Node *b = buscar_bst(pistas, s1);
                    printf(b? "Encontrada: %s\n": "Não encontrada.\n", b? b->chave: NULL);
                } else {
                    pistas = remover_bst(pistas, s1);
                    printf("Remoção (se existente) realizada.\n");
                }
                break;

            case 6:
                printf("\nPistas (ordenadas):\n"); inorder(pistas);
                break;

            case 7:
                printf("Pista: "); fgets(s1, MAXN, stdin); limpar_string(s1);
                printf("Suspeito: "); fgets(s2, MAXN, stdin); limpar_string(s2);
                associar_suspeito(s1, s2);
                printf("Associação criada/atualizada.\n");
                break;

            case 8:
                printf("Pista para busca: "); fgets(s1, MAXN, stdin); limpar_string(s1);
                {
                    char *res = buscar_suspeito(s1);
                    if (res) printf("Suspeito: %s\n", res);
                    else printf("Nenhuma associação.\n");
                }
                break;

            case 9:
                mostrar_hash();
                break;

            case 0:
                printf("Saindo...\n"); break;

            default:
                printf("Opção inválida.\n");
        }
    } while(opt != 0);

    free_room(mansao);
    free_bst(pistas);
    free_hash();
    return 0;
}
