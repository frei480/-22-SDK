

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationDescription ](ispecificationdescription.md) > [ISpecificationDescription - свойства ](ispecificationdescription_props.md) NeedRebuild - Необходимость перестроения спецификации | Scroll [ [ [ ](ispecificationdescription_objects.md "К следующему разделу")](ispecificationdescription_props.md "На уровень выше")](ispecificationdescription_layoutname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationdescription.md)

Тип данных: BOOL

Синтаксис Automation:

| NeedRebuild = Object.NeedRebuild | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.NeedRebuild = NeedRebuild | Установить свойство ([* ](1.md)) |
| NeedRebuild = Object.GetNeedRebuild() | Получить свойство ([**](2.md)) |
| Object.SetNeedRebuild (NeedRebuild) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_NeedRebuild( &NeedRebuild ) | Получить свойство |
| --- | --- |
| Object.put_NeedRebuild( NeedRebuild ) | Установить свойство |
  
Примечание:

1\. Свойство позволяет временно отключить обновление окна документа спецификации из функций API при создании и изменении объектов спецификации. А также ускорить:

•создание и изменение большого количества объектов,

•работу функции изменения имен исполнений в групповых спецификациях.

2\. При изменении объектов спецификации можно воспользоваться свойством [ISpecificationDescription::PerformanceName](ispecificationdescription_performancename.md) или методом [ISpecificationObject::Update](ispecificationobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |