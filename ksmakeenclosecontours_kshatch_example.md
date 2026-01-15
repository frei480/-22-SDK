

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


| » Нет разделов более высокого уровня « ksMakeEncloseContours, ksHatch - пример использования | Scroll |
| --- | --- |
  
RequestInfo info;

//обнулить структуру info;

memset(&info, 0, sizeof(info));

double x, y;

info.prompt = "Укажите точку внутри области";

int j = Cursor(&info, &x ,&y, 0);

if (j) {

HatchParam par;

memset(&par, 0, sizeof(par));

par.step = 2;

par.ang = 45;

//границы штриховки вычисляем

par.pBoundaries = ksMakeEncloseContours(0, x, y);

//штриховка

reference h = ksHatch(&par);

if (h) {

LightObj(h, 1);

Message("Создали штриховку в виде по точке внутри области");

LightObj(h, 0);

}

else

Error("Ошибка в задании штриховки");

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |