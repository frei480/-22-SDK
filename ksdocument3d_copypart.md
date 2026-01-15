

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) CopyPart - Создать копию заданного компонента с заданным положением | Scroll [ [ [ ](ksdocument3d_create.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_componentpositioner.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

LPDISPATCH CopyPart (LPDISPATCH sourcePart, LPDISPATCH newPlacement);

Синтаксис COM:

LPPART CopyPart (LPPART sourcePart, LPPLACEMENT newPlacement);

Входные параметры:

| sourcePart | \- указатель на интерфейс исходного компонента [ksPart](kspart.md) или [IPart](kspart.md), подлежащего копированию, |
| --- | --- |
| newPlacement | \- указатель на интерфейс положения создаваемой копии [ksPlacement](ksplacement.md) или [IPlacement](ksplacement.md). |
  
Возвращаемое значение:

|  | \- указатель на интерфейс компонента [ksPart](kspart.md) или [IPart](kspart.md). |
| --- | --- |
  
Примечание:

Если не задано положение копии компонента, она создается в начале координат.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |