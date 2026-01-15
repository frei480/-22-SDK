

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


| » Нет разделов более высокого уровня « ksColouring - Пример использования | Scroll |
| --- | --- |
  
//заливка цветом

Mtr(30,20,0,0.5);

char buf [128];

//построить заштрихованный квадрат

LineSeg (20, 30, 70, 30, 2);

LineSeg (70, 30, 70, 80, 2);

LineSeg (70, 80, 20, 80, 2);

LineSeg (20, 80, 20, 30, 2);

// залить квадрат цветом

if(ksColouring(RGB(168,0,168))) {

LineSeg (20, 30, 70, 30, 2);

LineSeg (70, 30, 70, 80, 2);

LineSeg (70, 80, 20, 80, 2);

LineSeg (20, 80, 20, 30, 2);

reference p = EndObj();

//взять параметры заливки - цвет

unsigned long col;

int t = GetObjParam(p, &col, sizeof(col), ALLPARAM);

sprintf(buf, " t = %d, color=%d ", t, col);

Message(buf);

DeleteMtr();

Mtr(0,0,0,2);

col = RGB(0, 255, 255);

//изменить параметры заливки - цвет

if(SetObjParam(p, &col, sizeof(col), ALLPARAM))

Message(" Изменили объект");

else

MessageBoxResult();

DeleteMtr();

}

else

MessageBoxResult();

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |