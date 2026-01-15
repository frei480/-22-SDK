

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


| [API интерфейсов. Версия 7](applicate.md) > [Управление изображением модели](view_managment.md) > [Интерфейс IViewProjectionManager](iviewprojectionmanager.md) > [IViewProjectionManager - методы](iviewprojectionmanager_methods.md) SetMatrix3D - Установить систему координат отображения модели в окне по матрице и масштабу | Scroll [ [ [ ](iviewprojection7.md "К следующему разделу")](iviewprojectionmanager_methods.md "На уровень выше")](iviewprojectionmanager_addunfoldprojection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](iviewprojectionmanager.md)

Синтаксис Automation:

BOOL SetMatrix3D( VARIANT Matrix3D, double Scale );

Синтаксис COM:

HRESULT SetMatrix3D( VARIANT Matrix3D, double Scale, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Matrix3D | \- динамический массив SAFEARRAY double (VT_ARRAY | VT_R8), |
| --- | --- |
| Scale | \- масштаб. |
  
Примечания:

В массиве должны лежать 16 элементов, которые представляют собой матрицу размера 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |