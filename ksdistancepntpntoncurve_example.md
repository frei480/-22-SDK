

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


| » Нет разделов более высокого уровня « ksDistancePntPntOnCurve - пример использования | Scroll |
| --- | --- |
  
double x, y;

if (::Cursor(NULL, &x, &y, NULL)) { // указываем кривую

reference curve = ::FindObj(x, y, 1000); // найти ближайшую кривую

double x1, y1;

if (::ExistObj(curve) && ::Cursor(NULL, &x, &y, NULL) // проверим, существует ли кривая

&& ::Cursor(NULL, &x1, &y1, NULL)) { // и укажем две точки на кривой

double len = ::ksDistancePntPntOnCurve(curve, x, y, x1, y1); // расстояние между точками

char buf[128];

::sprintf(buf, "Расстояние между точками = %g", len);

::Message(buf); // выведем результат

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |