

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс ILocalCoordinateSystem ](ilocalcoordinatesystem.md) > [ILocalCoordinateSystem - методы ](ilocalcoordinatesystem_methods.md) ReadFromFile - Прочитать файл с данными | Scroll [ [ [ ](ilocalcoordinatesystem_setassociationobject.md "К следующему разделу")](ilocalcoordinatesystem_methods.md "На уровень выше")](ilocalcoordinatesystem_initbymatrix3d.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystem.md)

Синтаксис Automation:

BOOL ReadFromFile( BSTR fileName );

Синтаксис COM:

HRESULT ReadFromFile( [in] BSTR fileName,

[out, retval] VARIANT_BOOL* Result);

Входные данные:

| fileName | \- полное имя файла. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха; |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Позволяет установить направление осей ЛСК в соответствии со значениями в текстовом файле. Файл должен быть записан с помощью метода [ILocalCoordinateSystem::WriteToFile](ilocalcoordinatesystem_writetofile.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |