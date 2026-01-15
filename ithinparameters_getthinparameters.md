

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IThinParameters ](ithinparameters.md) > [IThinParameters - методы ](ithinparameters_methods.md) GetThinParameters - Получить параметры тонкой стенки | Scroll [ [ [ ](ithinparameters_setthinparameters.md "К следующему разделу")](ithinparameters_methods.md "На уровень выше")](ithinparameters_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ithinparameters.md)

Синтаксис Automation:

BOOL GetThinParameters( BOOL * Thin,

Direction_Type * ThinType,

double * ThicknessNormal,

double * ThicknessReverse

Синтаксис COM:

HRESULT GetThinParameters( BOOL * Thin,

Direction_Type * ThinType,

double * ThicknessNormal,

double * ThicknessReverse

Выходные параметры:

| Thin | \- признак формирования тонкой стенки, |
| --- | --- |
| ThinType | \- направление формирования тонкой стенки, |
| ThicknessNormal | \- толщина стенки в направлении наружу, |
| ThicknessReverse | \- толщина стенки в направлении внутрь. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получать параметры тонкой стенки.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |