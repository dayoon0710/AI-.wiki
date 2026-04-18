# 실습 1: Claude 기본 사용법
## 2단계 : 첫 대화
<img width="713" height="776" alt="스크린샷 2026-04-18 132547" src="https://github.com/user-attachments/assets/10ed7321-289c-4b16-ba22-c05e39a14b59" />
<img width="593" height="306" alt="스크린샷 2026-04-18 132732" src="https://github.com/user-attachments/assets/86a5f27c-3275-4756-8780-19b9c58a0801" />


# 실습 2: PDF 문서 업로드 및 문서 요약 요청과 문서 기반 Q&A 
## 2단계: 문서 요약 요청 
<img width="647" height="783" alt="스크린샷 2026-04-18 132925" src="https://github.com/user-attachments/assets/362b763f-db5f-4ca2-b456-13e13cbe0529" />
<img width="672" height="757" alt="스크린샷 2026-04-18 132955" src="https://github.com/user-attachments/assets/55d25c77-3ec1-4945-8762-bafce5b0bdcb" />

## 3단계: 문서 기반 Q&A
<img width="672" height="757" alt="스크린샷 2026-04-18 132955" src="https://github.com/user-attachments/assets/81eedefb-5364-4533-9300-5e83af91697b" />
<img width="643" height="776" alt="스크린샷 2026-04-18 133009" src="https://github.com/user-attachments/assets/786a0444-695e-4af8-bf35-108269a2cca4" />
<img width="661" height="545" alt="스크린샷 2026-04-18 133021" src="https://github.com/user-attachments/assets/c4d8ab9a-29fd-4b9c-a7e2-d5651625e4fb" />
<img width="622" height="694" alt="스크린샷 2026-04-18 133046" src="https://github.com/user-attachments/assets/3f7c93c4-4712-4ae4-995e-06e29db34da9" />
<img width="606" height="634" alt="스크린샷 2026-04-18 133101" src="https://github.com/user-attachments/assets/fbc6aa56-a3fc-4b50-a35c-672feb611f17" />
<img width="581" height="363" alt="스크린샷 2026-04-18 133109" src="https://github.com/user-attachments/assets/031aa8ca-0deb-43f7-a225-3e6d66d38435" />


# 실습3 : 코딩 보조 심화- 코드 생성 
## 1) 복잡한 프로그램 생성 요청 
<img width="652" height="758" alt="스크린샷 2026-04-18 134523" src="https://github.com/user-attachments/assets/b3acb86d-e4ec-4ade-9eb9-858c51055a7c" />
```
/*
 * todo.c — Simple CLI To-Do List in C
 * Features: Add / View / Complete / Delete / JSON Save & Load
 */
 
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
 
/* ── Constants ─────────────────────────────── */
#define MAX_TODOS     100
#define MAX_TITLE_LEN 200
#define FILE_NAME     "todos.json"
 
/* ── Data Structure ────────────────────────── */
typedef struct {
    int  id;
    char title[MAX_TITLE_LEN];
    int  done;
} Todo;
 
/* ── Globals ────────────────────────────────── */
static Todo todos[MAX_TODOS];
static int  todo_count = 0;
static int  next_id    = 1;
 
/* ── Prototypes ─────────────────────────────── */
void print_menu();
void add_todo();
void view_todos();
void complete_todo();
void delete_todo();
void save_to_file();
void load_from_file();
void clear_buffer();
int  find_index(int id);
 
/* ── Main ───────────────────────────────────── */
int main(void) {
    load_from_file();
 
    puts("\n  ╔══════════════════════════════╗");
    puts("  ║    📝  TO-DO List             ║");
    puts("  ╚══════════════════════════════╝");
 
    int choice;
    while (1) {
        print_menu();
        printf("  >> ");
 
        if (scanf("%d", &choice) != 1) {
            puts("  ⚠  Invalid input.");
            clear_buffer();
            continue;
        }
        clear_buffer();
 
        switch (choice) {
            case 1: add_todo();      break;
            case 2: view_todos();    break;
            case 3: complete_todo(); break;
            case 4: delete_todo();   break;
            case 5: save_to_file();  break;
            case 0:
                save_to_file();
                puts("\n  Bye!\n");
                return 0;
            default:
                puts("  ⚠  Enter a number between 0 and 5.");
        }
    }
}
 
/* ── Menu ───────────────────────────────────── */
void print_menu(void) {
    puts("\n  ┌──────────────────────────────┐");
    puts("  │  1. Add      2. List          │");
    puts("  │  3. Done     4. Delete        │");
    puts("  │  5. Save     0. Quit          │");
    puts("  └──────────────────────────────┘");
}
 
/* ── Add ────────────────────────────────────── */
void add_todo(void) {
    if (todo_count >= MAX_TODOS) {
        printf("  ⚠  List is full. (max %d)\n", MAX_TODOS);
        return;
    }
 
    char title[MAX_TITLE_LEN];
    printf("  Title: ");
    fgets(title, sizeof(title), stdin);
    title[strcspn(title, "\n")] = '\0';
 
    if (strlen(title) == 0) {
        puts("  ⚠  Title cannot be empty.");
        return;
    }
 
    Todo *t = &todos[todo_count++];
    t->id   = next_id++;
    t->done = 0;
    strncpy(t->title, title, MAX_TITLE_LEN - 1);
    t->title[MAX_TITLE_LEN - 1] = '\0';
 
    printf("  ✔  Added: [%s]\n", t->title);
}
 
/* ── View ───────────────────────────────────── */
void view_todos(void) {
    if (todo_count == 0) {
        puts("  (No tasks yet)");
        return;
    }
 
    int done_count = 0;
    for (int i = 0; i < todo_count; i++)
        if (todos[i].done) done_count++;
 
    printf("\n  Total: %d  |  Done: %d  |  Pending: %d\n",
           todo_count, done_count, todo_count - done_count);
    puts("  ────────────────────────────────");
 
    for (int i = 0; i < todo_count; i++) {
        printf("  [%d] %s  %s\n",
               todos[i].id,
               todos[i].done ? "✅" : "⏳",
               todos[i].title);
    }
    puts("  ────────────────────────────────");
}
 
/* ── Complete ───────────────────────────────── */
void complete_todo(void) {
    if (todo_count == 0) { puts("  ⚠  No tasks."); return; }
 
    view_todos();
    printf("  Complete ID: ");
 
    int id;
    if (scanf("%d", &id) != 1) {
        puts("  ⚠  Invalid input."); clear_buffer(); return;
    }
    clear_buffer();
 
    int idx = find_index(id);
    if (idx == -1) { printf("  ⚠  ID %d not found.\n", id); return; }
    if (todos[idx].done) { puts("  ⚠  Already completed."); return; }
 
    todos[idx].done = 1;
    printf("  ✔  Completed: [%s]\n", todos[idx].title);
}
 
/* ── Delete ─────────────────────────────────── */
void delete_todo(void) {
    if (todo_count == 0) { puts("  ⚠  No tasks."); return; }
 
    view_todos();
    printf("  Delete ID: ");
 
    int id;
    if (scanf("%d", &id) != 1) {
        puts("  ⚠  Invalid input."); clear_buffer(); return;
    }
    clear_buffer();
 
    int idx = find_index(id);
    if (idx == -1) { printf("  ⚠  ID %d not found.\n", id); return; }
 
    printf("  Delete [%s]? (y/n): ", todos[idx].title);
    char c;
    scanf("%c", &c);
    clear_buffer();
    if (c != 'y' && c != 'Y') { puts("  Cancelled."); return; }
 
    char deleted[MAX_TITLE_LEN];
    strncpy(deleted, todos[idx].title, MAX_TITLE_LEN - 1);
 
    for (int i = idx; i < todo_count - 1; i++)
        todos[i] = todos[i + 1];
    todo_count--;
 
    printf("  🗑  Deleted: [%s]\n", deleted);
}
 
/* ── Save (JSON) ────────────────────────────── */
void save_to_file(void) {
    FILE *fp = fopen(FILE_NAME, "w");
    if (!fp) { printf("  ⚠  Cannot open %s\n", FILE_NAME); return; }
 
    fprintf(fp, "{\n  \"next_id\": %d,\n  \"todos\": [\n", next_id);
 
    for (int i = 0; i < todo_count; i++) {
        fprintf(fp, "    {\"id\": %d, \"title\": \"", todos[i].id);
        for (int j = 0; todos[i].title[j]; j++) {
            if      (todos[i].title[j] == '"')  fprintf(fp, "\\\"");
            else if (todos[i].title[j] == '\\') fprintf(fp, "\\\\");
            else                                fputc(todos[i].title[j], fp);
        }
        fprintf(fp, "\", \"done\": %d}%s\n",
                todos[i].done, i < todo_count - 1 ? "," : "");
    }
 
    fprintf(fp, "  ]\n}\n");
    fclose(fp);
    printf("  💾  Saved to %s\n", FILE_NAME);
}
 
/* ── Load (JSON) ────────────────────────────── */
void load_from_file(void) {
    FILE *fp = fopen(FILE_NAME, "r");
    if (!fp) return;
 
    char line[512];
    todo_count = 0;
 
    while (fgets(line, sizeof(line), fp)) {
        if (strstr(line, "\"next_id\"")) {
            sscanf(line, " \"next_id\": %d", &next_id);
            continue;
        }
        if (!strstr(line, "\"id\"") || !strstr(line, "\"title\"")) continue;
        if (todo_count >= MAX_TODOS) continue;
 
        int id, done;
        sscanf(line, " {\"id\": %d,", &id);
        sscanf(strstr(line, "\"done\""), "\"done\": %d}", &done);
 
        char title[MAX_TITLE_LEN] = {0};
        char *p = strstr(line, "\"title\": \"");
        if (p) {
            p += strlen("\"title\": \"");
            int k = 0;
            while (*p && k < MAX_TITLE_LEN - 1) {
                if (*p == '\\' && *(p+1) == '"')  { title[k++] = '"';  p += 2; }
                else if (*p == '\\' && *(p+1) == '\\') { title[k++] = '\\'; p += 2; }
                else if (*p == '"') break;
                else title[k++] = *p++;
            }
        }
 
        todos[todo_count].id   = id;
        todos[todo_count].done = done;
        strncpy(todos[todo_count].title, title, MAX_TITLE_LEN - 1);
        todo_count++;
    }
 
    fclose(fp);
    if (todo_count > 0)
        printf("  📂  Loaded %d task(s) from %s\n", todo_count, FILE_NAME);
}
 
/* ── Helpers ────────────────────────────────── */
int find_index(int id) {
    for (int i = 0; i < todo_count; i++)
        if (todos[i].id == id) return i;
    return -1;
}
 
void clear_buffer(void) {
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
}
```
## 2) 코드 리팩토링 요청
