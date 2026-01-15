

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationSubsections ](ispecificationsubsections.md) > [ISpecificationSubsections - методы ](ispecificationsubsections_methods.md) Add - Добавить новый подраздел | Scroll [ [ [ ](ispecificationtuningsections.md "К следующему разделу")](ispecificationsubsections_methods.md "На уровень выше")](ispecificationsubsections_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationsubsections.md)

Синтаксис Automation:

LPDISPATCH Add (BSTR Name, short Number);

Синтаксис COM:

HRESULT Add ([in] BSTR Name,

[in] short Number,

[out, retval] ISpecificationSubsections** Result);

Входные параметры:

| Name | \- имя подраздела, |
| --- | --- |
| Number | \- номер подраздела. |
  
Возвращаемое значение:

|  | \- Указатель на интерфейс подраздела спецификации [ISpecificationSubsection](ispecificationsubsection.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |