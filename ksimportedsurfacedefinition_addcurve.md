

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Описание импортированной поверхности (Интерфейсы ksImportedSurfaceDefinition, IImportedSurfaceDefinition) ](ksimportedsurfacedefinition.md) > [IImportedSurfaceDefinition - методы ](ksimportedsurfacedefinition_methods.md) AddCurve - Добавить кривую по массиву точек | Scroll [ [ [ ](ksimportedsurfacedefinition_addpoint.md "К следующему разделу")](ksimportedsurfacedefinition_methods.md "На уровень выше")](ksimportedsurfacedefinition_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](addcurve_example.md)

[Интерфейс...](ksimportedsurfacedefinition.md)

Синтаксис Automation:

BOOL AddCurve (VARIANT arr);

Синтаксис COM:

BOOL AddCurve (VARIANT arr);

Входные параметры:

| arr | \- массив координат точек кривой. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Тип переменной arr - VT_ARRAY | VT_R8. Одномерный SAFEARRAY массив double значений.

2\. Каждая точка представлена тремя координатами x, y, z. Следовательно число точек в массиве должно быть кратно.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |