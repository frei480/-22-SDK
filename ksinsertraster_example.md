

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


| » Нет разделов более высокого уровня « ksInsertRaster - Пример использования | Scroll |
| --- | --- |
  
RasterParam par; // параметры растрового обекта

par.place.xBase = 100; // точка привязки

par.place.yBase = 100;

par.place.ang = -20; // угол наклона

par.place.scale = 0.5; // масштаб

::strcpy (par.fileName, "C:\\\BROWNBEAR.jpg"); // имя файла растра

::ksInsertRaster (&par); // вставка растрового объекта

reference iter = ::CreateIterator (RASTER_OBJ, 0); // создать итератор по растровым объектам

if (iter) {

reference obj = ::MoveIterator (iter, 'F'); // смещаемся на первый объект

if (::ExistObj(obj)) { // если объект существует

Message("Меняем файл"); // сообщение

::GetObjParam(obj, &par, sizeof(RasterParam), ALLPARAM);

// считываем параметры объекта

::strcpy(par.fileName, "C:\\\WHITEBEAR.jpg"); // имя нового файла растра

par.place.ang = 0; // угол наклона

par.place.scale = 0; // масштаб

::SetObjParam (obj, &par, sizeof(RasterParam), ALLPARAM);

// изменяем параметры объекта

}

::DeleteIterator (iter); // удаляем итератор

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |