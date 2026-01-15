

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Трехмерное тело ](ca1747705.md) > [Интерфейс результатов пересечения тел (Интерфейсы ksIntersectionResult, IIntersectionResult) ](ksintersectionresult.md) > [IIntersectionResult - методы ](ksintersectionresult_methods.md) GetIntersectionType - Получить тип пересечения по индексу | Scroll [ [ [ ](ksmassinertiaparam.md "К следующему разделу")](ksintersectionresult_methods.md "На уровень выше")](ksintersectionresult_getcount.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksintersectionresult.md)

Синтаксис Automation:

long GetIntersectionType (long index);

Синтаксис COM:

long GetIntersectionType( long index );

Входные параметры:

| index | \- индекс пересечения. |
| --- | --- |
  
Возвращаемое значение:

|  | \- тип пересечения. |
| --- | --- |
  
Примечание:

Два тела в сборке могут иметь более одного пересечения. См. также [Типы пересечений](intersection_type.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |