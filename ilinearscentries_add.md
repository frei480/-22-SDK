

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс ILinearsCentries ](ilinearscentries.md) > [ILinearsCentries - методы ](ilinearscentries_methods.md) Add - Создает новый элемент и добавляет его в коллекцию | Scroll [ [ [ ](icutlines.md "К следующему разделу")](ilinearscentries_methods.md "На уровень выше")](ilinearscentries_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilinearscentries.md)

Синтаксис Automation:

LPDISPATCH Add( VARIANT BaseObjects, BOOL AutoFindOtherObjects, BOOL HasBreaks, double AxisAngle, double TurnAngle );

Синтаксис COM:

HRESULT Add( VARIANT BaseObjects, BOOL AutoFindOtherObjects, BOOL HasBreaks, double AxisAngle, double TurnAngle, ILinearCentres * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [ILinearCentres](ilinearcentres.md). |
| --- | --- |
  
Входные параметры:

| BaseObjects | \- Базовые окружности. |
| --- | --- |
| AutoFindOtherObjects | \- Автоматический поиск других подходящих окружностей, центры которых лежат на круговой осевой линии. |
| HasBreaks | \- С разрывами. |
| AxisAngle | \- Наклон первой оси. |
| TurnAngle | \- Угол раствора. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |