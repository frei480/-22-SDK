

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейс управления положением компонентов в сборке (Интерфейсы ksComponentPositioner, IComponentPositioner) ](kscomponentpositioner.md) > [IComponentPositioner - методы ](kscomponentpositioner_methods.md) Prepare - Подготовиться к перемещению компонента | Scroll [ [ [ ](kscomponentpositioner_rotatecomponent.md "К следующему разделу")](kscomponentpositioner_methods.md "На уровень выше")](kscomponentpositioner_movecomponent.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kscomponentpositioner.md)

Синтаксис Automation:

long Prepare(ksPart * part, Positioner_Type positionerType);

Синтаксис COM:

long Prepare(LPPART part, Positioner_Type positionerType);

Входные параметры:

| part | \- указатель на интерфейс компоненты [ksPart](kspart.md) или [IPart](kspart.md), |
| --- | --- |
| positionerType | \- [тип перемещения](positioner_type.md). |
  
Возвращаемое значение:

| 0 | \- в случае успешного завершения, |
| --- | --- |
| 1 | \- в случае неудачи. |
  
Примечание:

Окончание перемещения определяется вызовом метода [Finish](kscomponentpositioner_finish.md). Между ними может быть сколько угодно вызовов [MoveComponent](kscomponentpositioner_movecomponent.md) или [RotateComponent](kscomponentpositioner_rotatecomponent.md) в зависимости от указанного [типа перемещения](positioner_type.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |