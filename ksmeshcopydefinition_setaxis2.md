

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы копирования ](int_copy.md) > [Копия элементов детали по параллелограммной сетке( Интерфейсы ksMeshCopyDefinition и ICopyMeshDefinition) ](ksmeshcopydefinition.md) > [ICopyMeshDefinition -методы ](ksmeshcopydefinition_methods.md) SetAxis2 - Задать вторую ось операции | Scroll [ [ [ ](ksmeshcopydefinition_setcopyparamalongaxis.md "К следующему разделу")](ksmeshcopydefinition_methods.md "На уровень выше")](ksmeshcopydefinition_setaxis1.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmeshcopydefinition.md)

Синтаксис Automation:

BOOL SetAxis2 (LPDISPATCH entity);

Синтаксис COM:

BOOL SetAxis2 (LPENTITY);

Входные параметры:

| entity | \- указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md) (ось или прямолинейное ребро). |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Направление сетки можно определить, указывая ребра или оси, вдоль которых строится сетка. Если ось 1 определена, то игнорируется свойство [angle2](ksmeshcopydefinition_angle2.md) (Угол наклона 2-ой оси).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |