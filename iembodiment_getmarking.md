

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IEmbodiment ](iembodiment.md) > [IEmbodiment - методы ](iembodiment_methods.md) GetMarking - Обозначение исполнения | Scroll [ [ [ ](iembodiment_makeasembodiment.md "К следующему разделу")](iembodiment_methods.md "На уровень выше")](iembodiment_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iembodiment.md)

Синтаксис Automation:

BSTR GetMarking( ksVariantMarkingTypeEnum MarkingType, BOOL AddSystemDelimer );

Синтаксис COM:

HRESULT GetMarking( ksVariantMarkingTypeEnum MarkingType, BOOL AddSystemDelimer, BSTR * Result );

Возвращаемое значение:

|  | \- обозначение исполнения. |
| --- | --- |
  
Входные параметры:

| MarkingType | \- какую часть обозначения надо вернуть, |
| --- | --- |
| AddSystemDelimer | \- с разделителями. |
  
Метод возвращает обозначение исполнения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |