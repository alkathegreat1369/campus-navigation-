#include <stdio.h>

void pascal(void) {
    int i, j, value;
    printf("\nBonus: Pascal Triangle\n");
    for (i = 0; i < 5; i++) {
        value = 1;
        for (j = 0; j <= i; j++) {
            printf("%d ", value);
            value = value * (i - j) / (j + 1);
        }
        printf("\n");
    }
}

void groundFloor(void) {
    int c;
    printf("\n--- GROUND (1st) FLOOR ---\n");
    printf("[BA 1st Sem][Library][Pharmacy Lab][Boys WR]\n");
    printf("[Stairs Up][Girls WR][Computer Lab]\n");
    printf("[B.Com 1st][BBA 1st]\n");
    printf("============== HALL ==============\n");
    printf("[B.Pharma class][Male Staff Room][Principal Office]\n");
    printf("[RECEPTION AREA][Chairmen Office][Female Staff Room][BCA 1st Sem]\n");
    printf("      ^ Main Gate (Stairs)\n\n");
    printf("1.Library\n");
    printf("2.Pharmacy Lab\n");
    printf("3.Computer Lab\n");
    printf("4.BA 1st Sem class\n");
    printf("5.B.Com 1st Sem class\n");
    printf("6.BBA 1st Sem class\n");
    printf("7.BCA 1st Sem class\n");
    printf("8.B.Pharma class\n");
    printf("9.Principal Office\n");
    printf("10. Chairman Office\n");
    printf("11.Canteen\n");
    printf("12.Boys WR 13.Girls WR 14.Male Staff Room\n");
    printf("15.Female Staff Room 16.Underground Classes\n");
    printf("17.Boys Hostel\nChoice: ");
    if (scanf("%d", &c) != 1)
        return;

    if (c < 1 || c > 17) {
        printf("Galat choice\n");
        return;
    }
    printf("\n Come to Reception Hall.\n");
    switch (c) {
        case 1:  printf("Reception Hall se left jao, Library saamne wali line mein right side hai.\n"); break;
        case 2:  printf("Reception Hall se left jao, Pharmacy Lab samne wali line mei right side lib. ke bgl mein hai.\n"); break;
        case 3:  printf("Hall paar karo, right jao. Computer Lab hai.\n");
                 pascal();
                 break;
        case 4:  printf("Hall mein left end tak jao. BA 1st hai.\n"); break;
        case 5:  printf("Hall mein right jao, Computer Lab ke aage B.Com 1st.\n"); break;
        case 6:  printf("Hall mein right end tak jao. BBA 1st hai.\n"); break;
        case 7:  printf("Right mudo, Office ke aage BCA 1st hai.\n"); break;
        case 8:  printf("Left mudo, Principal Office ke aage B.Pharma hai.\n"); break;
        case 9:  printf("Left mudo, Principal Office bagal mein hai.\n"); break;
        case 10: printf("Right mudo, Office bagal mein hai.\n"); break;
        case 11: printf("Gate ki stairs ke left side Canteen hai.\n"); break;
        case 12: printf("Hall paar karo, stairs ke left mein Boys WR.\n"); break;
        case 13: printf("Hall paar karo, stairs ke right mein Girls WR.\n"); break;
        case 14: printf("Left mudo, Principal Office ke aage Male Staff Room.\n"); break;
        case 15: printf("Right mudo, Office ke aage Female Staff Room.\n"); break;
        case 16: printf("Hall ke left end par Underground Classes hain.\n"); break;
        case 17: printf("Hall ke left end se bahar Boys Hostel ki taraf jao.\n"); break;
    }
}

void toSecondFloor(void) {
    printf("\nReception se Hall paar karke saamne wali stairs chadho.\n");
}

void secondFloor(void) {
    int c;
    printf("\n--- SECOND FLOOR ---\n");
    printf("[Boys Common][BSc 1st][F9][F8]  [F6][F5][F4]\n");
    printf("================= HALL =================\n");
    printf("[F11][F10][Lab][Girls WR] ^ [Boys WR][F3 Lab][F2][F1]\n");
    printf("                       Stairs\n\n");
    printf("F room ke liye 1-11 likho (7 nahi hai)\n");
    printf("12.Lab 13.Boys Common 14.BSc 1st/Girls Common\n");
    printf("15.Boys WR 16.Girls WR\nChoice: ");
    if (scanf("%d", &c) != 1)
        return;

    if (c < 1 || c > 16 || c == 7) {
        printf("Galat choice\n");
        return;
    }
    toSecondFloor();
    switch (c) {
        case 1:  printf("Right end tak jao. F1 hai.\n"); break;
        case 2:  printf("Right jao, F1 se pehle F2 hai.\n"); break;
        case 3:  printf("Right jao, Boys WR ke aage F3 Lab hai.\n"); break;
        case 4:  printf("Hall paar karke right end par F4 hai.\n"); break;
        case 5:  printf("Hall paar karo, right jao. F5 hai.\n"); break;
        case 6:  printf("Hall paar karo, thoda right. F6 hai.\n"); break;
        case 8:  printf("Hall paar karo, thoda left. F8 hai.\n"); break;
        case 9:  printf("Hall paar karo, left jao. F9 hai.\n"); break;
        case 10: printf("Left jao, Lab ke aage F10 hai.\n"); break;
        case 11: printf("Left end tak jao. F11 hai.\n"); break;
        case 12: printf("Left jao, Girls WR ke aage Lab hai.\n"); break;
        case 13: printf("Hall paar karo, left jao. Boys Common Room.\n"); break;
        case 14: printf("Hall paar karo, left jao. F9 ke bagal mein.\n"); break;
        case 15: printf("Stairs ke right mein Boys WR hai.\n"); break;
        case 16: printf("Stairs ke left mein Girls WR hai.\n"); break;
    }
}

void thirdFloor(void) {
    toSecondFloor();
    printf("Boys WR ke bagal wali stairs se 3rd floor jao.\n");
    printf("Stairs ke just saamne Seminar Hall hai.\n");
}

int main(void) {
    int floor;

    printf("=== JNM COLLEGE MAP ===\n");
    do {
        printf("\n1.Ground Floor  2.Second Floor\n");
        printf("3.Seminar Hall (3rd Floor)  0.Exit\nChoice: ");
        if (scanf("%d", &floor) != 1)
            break;
        switch (floor) {
            case 1: groundFloor(); break;
            case 2: secondFloor(); break;
            case 3: thirdFloor(); break;
            case 0: printf("Hope you reached!\n"); break;
            default: printf("Galat choice\n");
        }
    } while (floor != 0);

    return 0;
}
