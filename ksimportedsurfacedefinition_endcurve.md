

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы дополнительных элементов ](int_additional.md) > [Описание импортированной поверхности (Интерфейсы ksImportedSurfaceDefinition, IImportedSurfaceDefinition) ](ksimportedsurfacedefinition.md) > [IImportedSurfaceDefinition - методы ](ksimportedsurfacedefinition_methods.md) EndCurve - Завершить создание новой кривой | Scroll [ [ [ ](ksthreaddefinition.md "К следующему разделу")](ksimportedsurfacedefinition_methods.md "На уровень выше")](ksimportedsurfacedefinition_clear.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksimportedsurfacedefinition.md)

Синтаксис Automation:

BOOL EndCurve();

Синтаксис COM:

BOOL EndCurve();

Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Перед добавлением точек кривой нужно открыть описание кривой методом [ksImportedSurfaceDefinition::BeginCurve.](ksimportedsurfacedefinition_begincurve.md)

Для добавления точек используется метод [ksImportedSurfaceDefinition::AddPoint](ksimportedsurfacedefinition_addpoint.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |