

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


| [API интерфейсов. Версия 7](applicate.md) > [Управление изображением модели](view_managment.md) > [Интерфейс IViewProjection7 ](iviewprojection7.md) > [IViewProjection7 - методы](iviewprojection7_methods.md) SetMatrix3D - Установить систему координат отображения модели в окне по матрице | Scroll [ [ [ ](iviewprojection7_update.md "К следующему разделу")](iviewprojection7_methods.md "На уровень выше")](iviewprojection7_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](iviewprojection7.md)

Синтаксис Automation:

BOOL SetMatrix3D( VARIANT Matrix3D );

Синтаксис COM:

HRESULT SetMatrix3D( VARIANT Matrix3D, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Matrix3D | \- Матрица. Динамический массив SAFEARRAY double (VT_ARRAY | VT_R8), |
| --- | --- |
  
Примечания:

Элементы матрицы возвращаются в виде одномерного массива из 16 элементов SafeAttray типа (VT_ARRAY | VT_R8).

Матрица имеет размер 4х4.

Подразделы:.

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |