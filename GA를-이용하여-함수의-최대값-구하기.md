# 함수의 최대값 구하기

f(x) = x * sin(10.*PI * x) + 3.5
탐색 범위: -1.0 <= x <= 2.0

[[https://github.com/namsong/GA/blob/master/plot-function.jpg|alt=함수그래프]]

## 표현
-1.0 부터 2.0 까지의 실수 x 를 19 비트의 바이너리로 표현한다. 
19 비트가 모두 0 이면 -1.0 이고, 모든 비트 1 이면 2.0 으로 해석된다.
바이너리 표현은 빌딩블럭이 만들어지기 쉽고, 1 점 교차변이, 플립 돌연변이 등의 
전통적인 유전연산자들을 사용할 수 있다.

> util.c 에는 바이너리를 주어진 범위의 실수값으로 변환하는 함수가 있다. 
>> double bin2real(byte *bits, int n, double xmin, double xmax);

## 유전연산자
* crossover: one_point_xover
* mutation: flip_mutation

교차변이로는 1 점 교차변이(one point crossover),
돌연변이로는 플립 돌연변이(flip mutation)
를 사용하였다.

## 선별
* selection: roulette_wheel

전통적인 선별 방식인 룰렛-휠 선별 방법을 사용하였다.

## 유전파라미터
* 모집단 크기(psize): 10
* 교차변이 확률(xrate): 0.9
* 돌연변이 확률(mrate): 0.01
* 최대 세대 교체수(maxgen): 100

``` C
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <time.h>
#include "ga.h"

ga_t *ga;

#define PI 3.14159265

double f(double x)
{
    return x * sin(10.*PI * x) + 3.5;
}

void genome_init(genome_t *one)
{
    int i;
	byte *genes = (byte *)one->buff;

    for (i = 0; i < one->length; i++) {
        genes[i] = rand() % 2;
    }
}

void genome_eval(genome_t *one)
{
    double x;
	byte *genes = (byte *)one->buff;

    x = bin2real(genes, one->length, -1.0, 2.0);
    one->value = f(x);
}

void flip_mutation(genome_t *one, double mrate)
{
    int i;
	byte *genes = (byte *)one->buff;

    for (i = 0; i < one->length; i++) {
        if (randp() < mrate) {
            genes[i]++;
            genes[i] %= 2;
        }
    }
}

void genome_print(genome_t *g)
{
    int i;
	byte *genes = (byte *)g->buff;
    double x = bin2real(genes, g->length, -1., 2.);
    double f = g->value;

    printf("%10.6f(%10.6f) : ", x, f);
    for (i = g->length - 1; i >= 0; i--) {
        putchar('0' + genes[i]);
    }
    putchar('\n');
}

void pop_print(pop_t *p)
{
    int g;
    for (g = 0; g < p->psize; g++) {
        genome_print(p->genomes[g]);
    }
}

int main(int argc, char *argv[])
{
    srand( (unsigned)time( NULL ) );

    ga = ga_new(10, sizeof(byte), 19);

    ga->xrate = 0.9;
    ga->mrate = 0.1;
    ga->maxgen = 100;
    ga->maxmin = MAXIMIZE;
    ga->elitism = true;

    ga->genome_init = genome_init;
    ga->genome_eval = genome_eval;
    ga->selection  = roulette_wheel;
    ga->crossover  = one_point_xover;
    ga->mutation   = flip_mutation;

    ga_run(ga);

    genome_print(ga->best);
	printf("\n");

    pop_print(ga->newpop);

    ga_del(&ga);

    getchar();
    return 0;
}
```

