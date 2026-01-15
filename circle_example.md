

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


| » Нет разделов более высокого уровня « Circle - Пример использования | Scroll |
| --- | --- |
  
void Circle_Example (void)

{

int tc = 1; /сплошная основная

int tl = 3; /осевая линия

reference l1, l2, c1, c2 ;

double x=30, y=20;

double rad1=5; //радиус внутренней окружности

double rad2=8; //радиус внешней окружности

//задание осевых линий

l1 = LineSeg (x-rad2-5, y,x+rad2+5, y, tl);

l2 = LineSeg (x, y-rad2-5, x, y+rad2+5, tl);

//задание окружностей

c1 = Circle (x, y, rad1, tc);

c2 = Circle (x, y, rad2, tc);

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |