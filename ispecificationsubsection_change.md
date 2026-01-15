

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationSubsection ](ispecificationsubsection.md) > [ISpecificationSubsection - методы ](ispecificationsubsection_methods.md) Change - Изменить параметры подраздела | Scroll [ [ [ ](ispecificationsubsection_delete.md "К следующему разделу")](ispecificationsubsection_methods.md "На уровень выше")](ispecificationsubsection_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationsubsection.md)

Синтаксис Automation:

BOOL Change (BSTR Name, short Number);

Синтаксис COM:

HRESULT Change ([in] BSTR Name,

[in] short Number,

[out, retval] VARIANT_BOOL* pVal);

Входные параметры:

| Name | \- новое имя подраздела, |
| --- | --- |
| Number | \- новый номер подраздела. |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |