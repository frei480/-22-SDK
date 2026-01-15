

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


| » Нет разделов более высокого уровня « ksCouplingCircleCircle - пример использования | Scroll |
| --- | --- |
  
//поиск окружностей сопряжения для двух окружностей

double rad = 20;

int kp;

CON con[8];

Circle(100, 100, 100, 1);

Circle(100, 150, 100, 1);

ksCouplingCircleCircle(100, 100, 100, //параметры первой окружности

100, 150, 100, //параметры второй окружности

rad, &kp, con);

//отрисуем окружности и точки сопряжения

for (short i = 0 ; i<8; i) {

Circle(con[i].xc, con[i].yc, rad,2);

Point(con[i].x1,con[i].y1,i);

Point(con[i].x2,con[i].y2,i);

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |