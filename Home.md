Welcome to the DeGSA wiki! error data base:

 [1.] Несоответствие типов аргументов при вызове атомарного ФК:

LuNA:
import printVal(real) as print;
print(1.0);

C++:
void printVal(int val) {
	printf(“%d\n”, val);
}

Реакция: вывод случайного целого числа.


[2.] Несуществующая LuNA-подпрограмма:

LuNA:
print("129.0");
import printstr(string) as prints; //неверно написано название подпрограммы

Реакция:


[3.] Повторная инициализация ФД:

LuNA:
import c_init(int, name) as init;
df x;
init(1, x[1]);
init(2, x[1]);

C++:
void c_init(int val, OutputDF &df){
	df.setValue(val);
}

Реакция:


[4.] Несоответствие типов аргументов при вызове структурированного ФК:
Частный случай: неверный порядок аргументов при вызове.

LuNA:
import c_init(int, name) as init;
df res;
init(res[0], 10);

Реакция:


[5.] Попытка использования неинициализированного ФД:

LuNA:
import c_print(real) as printFloat;
df x;
printFloat(x[0]);

Может произойти, например, из-за неверного определения границ оператора for (обе границы достигаются):

LuNA:
init(1, x[0]);
for i = 0..1 {
	print(x[i]);
}

Реакция: программа зависнет (один блок будет вечно ждать результатов ФВ, хотя самого ФВ нет). Стоит отметить, что ФВ независимы, и программа может частично посчитать необходимое.

[6.] Несовпадение количества аргументов при объявлении ФК и его вызове:

LuNA:
sub solve(int size, name a, name x, name b, int iterations){
	*тело*
}

sub main(){
	solve(a, x, b, iterations);
}

Реакция:


[7.] Два или более объявлений ФД в подпрограмме:

LuNA:
sub main() {
	df x;
	df y;
}
Реакция:


[8.] Несоответствие типов LuNA при присваивании:

LuNA:
sub main(){
	df x, y, z;
	x = 1;
	y = z;
}
Реакция:


[9.] Использование ФД после его удаления:

LuNA:

C++:


Реакция:
программа срабатывает.

[10.] Неиспользуемый ФД:

LuNA:

import print(real) as print;

sub main(){
	df x;
	sub print(1.0);
}

Реакция: программа сработает.

[11.] Импорт нескольких разных функций под одним алиасом:

LuNA:

import printa(real) as print;
import printb(real) as print;

sub main(){
	print(1.0);
}

Реакция: программа сработает, вызовется printb (т.е. вызывается последняя функция).

[12.] Нет main:

LuNA:


Реакция:


[13.] DF с одинаковыми названиями в одной области видимости:

LuNA:


Реакция:


