<div dir="rtl">

### רגע, מה עוד מעניין במייקפייל?
מייקפייל בעולם האמיתי בדרך כלל לא נראה ככה:
<div dir="ltr">

```
executable: dep1.o dep2.o dep3.o global.h
&nbsp; gcc -g dep1.o dep2.o dep3.o -ansi -Wall -pedantic -lm -o executable
dep1.o: dep1.c global.h
&nbsp; gcc -c dep1.c -ansi -Wall -pedantic -lm -o dep1.o
dep2.o: dep2.c global.h
&nbsp; gcc -c dep2.c -ansi -Wall -pedantic -lm -o dep2.o
dep1.o: dep2.c global.h
&nbsp; gcc -c dep2.c -ansi -Wall -pedantic -lm -o dep2.o
```
</div>

אלא יותר ככה:

<div>