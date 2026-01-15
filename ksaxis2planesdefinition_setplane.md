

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы вспомогательной геометрии ](int_geometry.md) > [Ось на пересечении плоскостей (Интерфейсы ksAxis2PlanesDefinition, IAxis2PlanesDefinition) ](ksaxis2planesdefinition.md) > [ksAxis2PlanesDefinition - методы ](ksaxis2planesdefinition_methods.md) SetPlane - Изменить указатель на интерфейс базовой плоскости с указанным номером | Scroll [ [ [ ](ksaxisoperationsdefinition.md "К следующему разделу")](ksaxis2planesdefinition_methods.md "На уровень выше")](ksaxis2planesdefinition_getplane.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksaxis2planesdefinition.md)

Синтаксис Automation:

BOOL SetPlane(long number, LPDISPATCH plane);

Синтаксис COM:

BOOL SetPlane(long number, LPENTITY plane);

Входные параметры:

| plane | \- указатель на интерфейс плоскости [ksEntity](ksentity.md) или [IEntity](ksentity.md), |
| --- | --- |
| number | \- номер плоскости (1 или 2). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |