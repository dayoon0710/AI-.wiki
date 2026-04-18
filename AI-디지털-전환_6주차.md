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
<img width="652" height="758" alt="스크린샷 2026-04-18 134523" 

```
/*
 * todo.c
 * Simple To-Do List Program in C
 * Features: Add / View / Complete / Delete / Save & Load (JSON)
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_TODOS     100
#define MAX_TITLE_LEN 200
#define FILENAME      "todos.json"

typedef struct {
    int  id;
    char title[MAX_TITLE_LEN];
    int  done;  /* 0 = pending, 1 = done */
} Todo;

static Todo todos[MAX_TODOS];
static int  count   = 0;
static int  next_id = 1;

/* ---------- helpers ---------- */

static void flush_stdin(void)
{
    int c;
    while ((c = getchar()) != '\n' && c != EOF)
        ;
}

static int find_by_id(int id)
{
    for (int i = 0; i < count; i++)
        if (todos[i].id == id)
            return i;
    return -1;
}

/* ---------- core functions ---------- */

static void add_todo(void)
{
    if (count >= MAX_TODOS) {
        printf("Error: list is full (max %d).\n", MAX_TODOS);
        return;
    }

    char title[MAX_TITLE_LEN];
    printf("Title: ");
    fgets(title, sizeof(title), stdin);
    title[strcspn(title, "\n")] = '\0';

    if (title[0] == '\0') {
        printf("Error: title cannot be empty.\n");
        return;
    }

    todos[count].id   = next_id++;
    todos[count].done = 0;
    strncpy(todos[count].title, title, MAX_TITLE_LEN - 1);
    todos[count].title[MAX_TITLE_LEN - 1] = '\0';
    count++;

    printf("Added: \"%s\"\n", title);
}

static void view_todos(void)
{
    if (count == 0) {
        printf("No tasks.\n");
        return;
    }

    int done_count = 0;
    for (int i = 0; i < count; i++)
        if (todos[i].done) done_count++;

    printf("\n  ID  Status     Title\n");
    printf("  --  ---------  -----\n");
    for (int i = 0; i < count; i++) {
        printf("  %2d  %-9s  %s\n",
               todos[i].id,
               todos[i].done ? "[done]" : "[pending]",
               todos[i].title);
    }
    printf("\n  Total: %d  |  Done: %d  |  Pending: %d\n",
           count, done_count, count - done_count);
}

static void complete_todo(void)
{
    if (count == 0) { printf("No tasks.\n"); return; }

    view_todos();

    int id;
    printf("Mark done (ID): ");
    if (scanf("%d", &id) != 1) {
        printf("Error: invalid input.\n");
        flush_stdin();
        return;
    }
    flush_stdin();

    int idx = find_by_id(id);
    if (idx == -1)       { printf("Error: ID %d not found.\n", id); return; }
    if (todos[idx].done) { printf("Already done.\n");               return; }

    todos[idx].done = 1;
    printf("Marked as done: \"%s\"\n", todos[idx].title);
}

static void delete_todo(void)
{
    if (count == 0) { printf("No tasks.\n"); return; }

    view_todos();

    int id;
    printf("Delete (ID): ");
    if (scanf("%d", &id) != 1) {
        printf("Error: invalid input.\n");
        flush_stdin();
        return;
    }
    flush_stdin();

    int idx = find_by_id(id);
    if (idx == -1) { printf("Error: ID %d not found.\n", id); return; }

    char confirm;
    printf("Delete \"%s\"? (y/n): ", todos[idx].title);
    scanf("%c", &confirm);
    flush_stdin();
    if (confirm != 'y' && confirm != 'Y') { printf("Cancelled.\n"); return; }

    char title[MAX_TITLE_LEN];
    strncpy(title, todos[idx].title, MAX_TITLE_LEN - 1);

    for (int i = idx; i < count - 1; i++)
        todos[i] = todos[i + 1];
    count--;

    printf("Deleted: \"%s\"\n", title);
}

static void save_to_file(void)
{
    FILE *fp = fopen(FILENAME, "w");
    if (fp == NULL) { printf("Error: cannot open %s\n", FILENAME); return; }

    fprintf(fp, "{\n  \"next_id\": %d,\n  \"todos\": [\n", next_id);

    for (int i = 0; i < count; i++) {
        fprintf(fp, "    {\"id\": %d, \"title\": \"", todos[i].id);

        for (int j = 0; todos[i].title[j] != '\0'; j++) {
            if      (todos[i].title[j] == '"')  fprintf(fp, "\\\"");
            else if (todos[i].title[j] == '\\') fprintf(fp, "\\\\");
            else                                fputc(todos[i].title[j], fp);
        }

        fprintf(fp, "\", \"done\": %d}%s\n",
                todos[i].done, (i < count - 1) ? "," : "");
    }

    fprintf(fp, "  ]\n}\n");
    fclose(fp);
    printf("Saved to %s\n", FILENAME);
}

static void load_from_file(void)
{
    FILE *fp = fopen(FILENAME, "r");
    if (fp == NULL) return;

    char line[512];
    count = 0;

    while (fgets(line, sizeof(line), fp)) {
        if (strstr(line, "\"next_id\"")) {
            sscanf(line, " \"next_id\": %d", &next_id);
            continue;
        }

        if (!strstr(line, "\"id\"") || !strstr(line, "\"title\"")) continue;
        if (count >= MAX_TODOS) continue;

        int id, done;
        sscanf(line, " {\"id\": %d,", &id);
        sscanf(strstr(line, "\"done\""), "\"done\": %d}", &done);

        char title[MAX_TITLE_LEN] = {0};
        char *p = strstr(line, "\"title\": \"");
        if (p) {
            p += strlen("\"title\": \"");
            int k = 0;
            while (*p != '\0' && k < MAX_TITLE_LEN - 1) {
                if      (*p == '\\' && *(p+1) == '"')  { title[k++] = '"';  p += 2; }
                else if (*p == '\\' && *(p+1) == '\\') { title[k++] = '\\'; p += 2; }
                else if (*p == '"') break;
                else title[k++] = *p++;
            }
        }

        todos[count].id   = id;
        todos[count].done = done;
        strncpy(todos[count].title, title, MAX_TITLE_LEN - 1);
        count++;
    }

    fclose(fp);
    if (count > 0)
        printf("Loaded %d task(s) from %s\n", count, FILENAME);
}

/* ---------- menu & main ---------- */

static void print_menu(void)
{
    printf("\n");
    printf("  1. Add task\n");
    printf("  2. View tasks\n");
    printf("  3. Mark done\n");
    printf("  4. Delete task\n");
    printf("  5. Save\n");
    printf("  0. Quit\n");
    printf("\n  Choice: ");
}

int main(void)
{
    load_from_file();
    printf("=== To-Do List ===\n");

    int choice;
    while (1) {
        print_menu();

        if (scanf("%d", &choice) != 1) {
            printf("Error: enter a number.\n");
            flush_stdin();
            continue;
        }
        flush_stdin();
        printf("\n");

        switch (choice) {
            case 1: add_todo();      break;
            case 2: view_todos();    break;
            case 3: complete_todo(); break;
            case 4: delete_todo();   break;
            case 5: save_to_file();  break;
            case 0:
                save_to_file();
                printf("Goodbye.\n");
                return 0;
            default:
                printf("Error: enter 0-5.\n");
        }
    }
}
```

## 2) 코드 리팩토링 요청
<img width="703" height="693" alt="스크린샷 2026-04-18 140049" src="https://github.com/user-attachments/assets/d4fb1a4f-923e-4494-b44f-3298336f8f2c" />
<img width="641" height="476" alt="스크린샷 2026-04-18 140058" src="https://github.com/user-attachments/assets/b73dae12-1cbb-4d20-94e3-c539576fe58c" />

## 3) 코드 분석 요청
<img width="641" height="476" alt="스크린샷 2026-04-18 140058" src="https://github.com/user-attachments/assets/85f66409-1920-4752-81d6-462563243c06" />
<img width="629" height="711" alt="스크린샷 2026-04-18 140420" src="https://github.com/user-attachments/assets/878c1d56-bd40-4175-bb89-a41ac50543b4" />
<img width="620" height="742" alt="스크린샷 2026-04-18 140440" src="https://github.com/user-attachments/assets/48afa891-655f-4525-81a6-aaa9afb2cee9" />
<img width="632" height="741" alt="스크린샷 2026-04-18 140452" src="https://github.com/user-attachments/assets/6e64c9a6-817d-4deb-9cc0-6636203632b1" />
<img width="703" height="693" alt="스크린샷 2026-04-18 140049" src="https://github.com/user-attachments/assets/858fe65a-1fab-4eef-89bc-16a167718ef4" />


# 실습 4: ChatGPT vs Claude 비교 
## 1) 질문 비교 
Claude
<img width="467" height="227" alt="스크린샷 2026-04-18 140754" src="https://github.com/user-attachments/assets/97db7530-66cd-4a8d-834a-344a50ab768a" />
<img width="574" height="645" alt="스크린샷 2026-04-18 140746" src="https://github.com/user-attachments/assets/18b9e73d-a74d-4141-9915-4d0858f39e4f" />

Chat Gpt
<img width="525" height="487" alt="스크린샷 2026-04-18 140818" src="https://github.com/user-attachments/assets/93e10641-b61b-433b-a5a2-b0ed6d3dda59" />
<img width="576" height="725" alt="스크린샷 2026-04-18 140811" src="https://github.com/user-attachments/assets/d2848a12-4a24-4997-931c-3a4c19e64cb0" />

## 2) 창의적 글쓰기
<img width="465" height="305" alt="스크린샷 2026-04-18 141223" src="https://github.com/user-attachments/assets/b058246a-bd56-42ed-847a-43f1509bd57f" />
<img width="515" height="120" alt="스크린샷 2026-04-18 141236" src="https://github.com/user-attachments/assets/c0ae7201-efa0-4ef4-b15d-3e007ed4eb3a" />

## 3) 비교 분석
- 논리적 분석 : Claude (글쓰기나 내용면에서 좀 더 유용)
- 창의적 글쓰기: Chat Gpt(짧고 굵은 느낌의 내용)
- 응답 스타일: Claude (좀 더 효율적으로 사용할 수 있음) 
- 개인 선호도: 클로드- 4.5점(속도가 다른 AI보다 느림), ChatGPt - 3.5점(내용면이나 출처면에서 떨어지는 부분이 많으나 창의성은 괜찮음) 