#include <stdio.h>
#include <string.h>
#define MAX_STUDENTS 50
#define MAX_EVENTS 5
typedef enum {
    CULTURAL,
    SPORTS,
    TECHNICAL
} EventType;
typedef union {
    int culturalScore;
    int sportsScore;
    int technicalScore;
} Score;
typedef struct {
    char eventName[30];
    EventType type;
    int maxMarks;
    Score score;
} Event;
typedef struct {
    char phone[15];
    char email[30];
} Contact;
typedef struct {
    int roll;
    char name[30];
    int age;
    Contact contact;
    int eventCount;
    Event events[MAX_EVENTS];
    int totalMarks;
    float average;
    char grade;
} Student;
void addStudent(Student students[], int count);
void calculateResult(Student students[], int index);
char calculateGrade(float avg);
void displayStudent(Student s);
void searchStudent(Student students[], int count, int roll);
void rankStudents(Student students[], int count);

















