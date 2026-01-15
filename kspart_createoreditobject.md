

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) CreateOrEditObject - Запустить процесс создания или редактирования объекта | Scroll [ [ [ ](kspart_curveintersection.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_colorparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

LPDISPATCH CreateOrEditObject (short objType, LPDISPATCH editObj);

Синтаксис COM:

LPENTITY CreateOrEditObject (short objType, LPENTITY editObj);

Входные параметры:

| objType | \- тип создаваемого объекта, выбирается из [Obj3dType](obj3dtype.md), |
| --- | --- |
| editObj | \- редактируемый объект. |
  
[Типы компонентов...](part_type.md)

Возвращаемое значение:

|  | \- Указатель на интерфейс объекта [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Примечание:

1\. Для создания нового объекта необходимо передать методу тип objType и нулевой указатель editObj.

2\. Для редактирования уже существующего объекта необходимо передать методу указатель editObj на этот объект, переданный тип objType при этом игнорируется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |