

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс коллекции проекций отображения модели (Интерфейсы ksViewProjectionCollection, IViewProjectionCollection) ](ksviewprojectioncollection.md) > [Проекции отображения модели в окне (Интерфейсы ksViewProjection, IViewProjection) ](ksviewprojection.md) > [IViewProjection - методы ](ksviewprojection_methods.md) SetMatrix3D - Установить систему координат отображения модели в окне по матрице | Scroll [ [ [ ](ksviewprojection_setplacement.md "К следующему разделу")](ksviewprojection_methods.md "На уровень выше")](ksviewprojection_setcurrent.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksviewprojection.md)

Синтаксис Automation:

VARIANT_BOOL SetMatrix3D (VARIANT Matrix3D);

Синтаксис COM:

BOOL SetMatrix3D (VARIANT Matrix3D);

Входные параметры:

| Динамический массив SAFEARRAY double (VT_ARRAY | VT_R8). В массиве должны лежать 16 элементов, которые представляют собой матрицу размера 4х4. |
---  
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Для отображения данной проекции в модели надо после установки системы координат вызвать метод [SetCurrent](ksviewprojection_setcurrent.md).

2\. Матрицу можно получить у ассоциативного вида методом [ksDocument2D::ksAssociationViewMatrix3D](ksdocument2d_ksassociationviewmatrix3d.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |