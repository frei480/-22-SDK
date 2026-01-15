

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


| » Нет разделов более высокого уровня « Mtr, DeleteMtr - Пример использования | Scroll |
| --- | --- |
  
void Mtr_Example (void) {

int t = 1; /*сплошная основная */

reference l1, l2, l3, l4 ;

double B=100, H=40;

/* задание 4-х отрезков прямоугольника */

/* длиной B и высотой H */

/* в системе координат с началом 50,50, */

/* и поворотом 45 градусов */

Mtr (50, 50, 45, 1);

l1 = LineSeg (0, 0, 0, H, t);

l2 = LineSeg (0, H, B, H, t);

l3 = LineSeg (B, H, B, 0, t);

l4 = LineSeg (B, 0, 0, 0, t);

DeleteMtr ();

}; /* Mtr_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |