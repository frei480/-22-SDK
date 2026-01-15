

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IEmbodiment ](iembodiment.md) > [IEmbodiment - методы ](iembodiment_methods.md) SetMarking - Обозначение исполнения | Scroll [ [ [ ](iembodiment_setmaterial.md "К следующему разделу")](iembodiment_methods.md "На уровень выше")](iembodiment_makeasvariant.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iembodiment.md)

Синтаксис Automation:

BOOL SetMarking( ksVariantMarkingTypeEnum MarkingType, BSTR Marking );

Синтаксис COM:

HRESULT SetMarking( ksVariantMarkingTypeEnum MarkingType, BSTR Marking, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| MarkingType | \- какую часть обозначения надо установить, |
| --- | --- |
| Marking | \- обозначение. |
  
Метод устанавливает обозначение исполнения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |