

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| » Нет разделов более высокого уровня « Пример использования функций ввода параметров | Scroll |
| --- | --- |
  
void MessageEsc(void) {

Message(Отказ от ввода);

}

void Read_Example (void) {

int I; long l; double r;

char s[80], buf[80];

if (ReadInt(Ввод целого числа, 5, 0, 999, &i)) {

sprintf(buf, Результат= %4d, i);

Message(buf);

}

else MessageEsc();

if (ReadLong(Ввод длинного целого , 77, 0, 999, &l)) {

sprintf(buf, Результат= %4d, I);

Message(buf);

}

else MessageEsc();

if (ReadDouble(Ввод действительного числа, 5, 0, 999, &r)) {

sprintf(buf, Результат= %5.1f, r);

Message(buf);

}

else MessageEsc();

if (ReadString(Ввод строки, s))

Message(s);

else MessageEsc();

}; /* Read_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |