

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [Наследники - вспомогательные объекты ](bc2284488.md) > [Интерфейс ILocalCoordinateSystem ](ilocalcoordinatesystem.md) > [ILocalCoordinateSystem - методы ](ilocalcoordinatesystem_methods.md) InitByMatrix3D - Установить систему координат по матрице | Scroll [ [ [ ](ilocalcoordinatesystem_readfromfile.md "К следующему разделу")](ilocalcoordinatesystem_methods.md "На уровень выше")](ilocalcoordinatesystem_getvector.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilocalcoordinatesystem.md)

Синтаксис Automation:

BOOL InitByMatrix3D( VARIANT mtr );

Синтаксис COM:

HRESULT InitByMatrix3D( VARIANT mtr, BOOL * Result );

Входные параметры:

| mtr | \- массив SafeAttray типа (VT_ARRAY | VT_R8). |
| --- | --- |
  
Примечание:

1\. Элементы матрицы возвращаются в виде одномерного массива из 16 элементов.

2\. Матрица имеет размер 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |