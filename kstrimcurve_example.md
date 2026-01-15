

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


| » Нет разделов более высокого уровня « ksTrimCurve - пример использования | Scroll |
| --- | --- |
  
reference iter = ::CreateIterator(ALL_OBJ, 0); // итератор по всем объектам

if (iter) {

reference obj = ::MoveIterator(iter, 'F'); // первый объект

// если объект геометрический - усечем его

if (::IsGeomObject(obj)) {

reference newCurve = ::ksTrimCurve(obj, 0, 20, 0, -20, 1, false);

if (newCurve) {

::LightObj(newCurve, 1); // подсветим объект

::Message ("Усекли кривую"); // выдадим сообщение

::LightObj(newCurve, 0); // погасим подсветку объекта

}

}

::DeleteIterator(iter); // удалить итератор

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |