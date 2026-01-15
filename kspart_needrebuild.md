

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - свойства ](kspart_props.md) needRebuild - Необходимость перестроения объектов при изменении их свойств | Scroll [ [ [ ](kspart_propertyobjecteditable.md "К следующему разделу")](kspart_props.md "На уровень выше")](kspart_name.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Тип данных: BOOL

Значения свойства:

| TRUE | \- При вызове метода [ksEntity](ksentity_update.md) после установки модельному объекту новых свойств модель будет перестроена, |
| --- | --- |
| FALSE | \- модель перестраиваться не будет. |
  
Синтаксис Automation:

| needRebuild = iPart.needRebuild | Получить свойство ([* ](1.md)) |
| --- | --- |
| iPart.needRebuild = needRebuild | Установить свойство ([* ](1.md)) |
| needRebuild = iPart.GetNeedRebuild() | Получить свойство ([**](2.md)) |
| iPart.SetNeedRebuild (needRebuild) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| needRebuild = iPart->GetNeedRebuild() | Получить свойство |
| --- | --- |
| iPart->SetNeedRebuild (needRebuild) | Установить свойство |
  
Примечания:

Если необходимо изменить свойства нескольких объектов, то достаточно одного перестроения модели после установки новых свойств всем модельным объектам. Для этого перед изменением свойств объектов нужно установить значение этого свойства равным FALSE, поменять свойства объектов и вызвать у каждого из них метод [ksEntity::Update](ksentity_update.md), а затем вызвать метод [ksPart::RebuildModelEx](kspart_rebuildmodelex.md) с параметром redraw равным TRUE.

Если значению данного свойства установлено FALSE, то после каждого вызова метода ksEntity::Update у объекта модель будет перестраиваться.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |