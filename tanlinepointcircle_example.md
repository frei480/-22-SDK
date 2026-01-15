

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


| » Нет разделов более высокого уровня « TanLinePointCircle- пример использования | Scroll |
| --- | --- |
  
void TanLinePointCircle_Example (void) {

double x[2], y[2];

int k, i;

Circle ( 60, 60, 30, 1);

Point ( 20, 50, 1);

TanLinePointCircle (20, 50, 60, 60, 30, &k, x, y);

gprintf(Количество касаний = %2d, k);

if (k)

for (I=0; i<k; I) {

LineSeg (20, 50, x[i], y[i], 1); /* линия касания */

Point (x[i], y[i], 1); /* точка касания */

}

}; /* TanLinePointCircle_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |