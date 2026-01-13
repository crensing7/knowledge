- Input to array
```
#define BUFFER 1000
int c;
char array[BUFFER];

i = 0;
while ((c = getchar()) != EOF && i < BUFFER - 1) {
	array[i++] = c;
}
array[i] = '\0';
```