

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


| [API интерфейсов. Версия 7](applicate.md) > [Управление изображением модели](view_managment.md) > [Интерфейс IViewProjectionManager](iviewprojectionmanager.md) > [IViewProjectionManager - свойства](iviewprojectionmanager_propers.md) Matrix3D - Текущая матрица отображения в окне документа | Scroll [ [ [ ](iviewprojectionmanager_scale.md "К следующему разделу")](iviewprojectionmanager_propers.md "На уровень выше")](iviewprojectionmanager_count.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс](iviewprojectionmanager.md)

Тип данных:VARIANT

Синтаксис Automation:

| Matrix3D = Object.Matrix3D | Получить свойство ([* ](1.md)) |
| --- | --- |
| Matrix3D = Object.GetMatrix3D() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Matrix3D( &Matrix3D ) | Получить свойство |
| --- | --- |
  
Примечание:

1.Свойство доступно только для чтения.

2.Для изменения текущей ориентации используется метод [IViewProjection7_SetMatrix3D](iviewprojection7_setmatrix3d.md).

3.Элементы матрицы возвращаются в виде одномерного массива из 16 элементов SafeAttray типа (VT_ARRAY | VT_R8). Матрица имеет размер 4х4.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |