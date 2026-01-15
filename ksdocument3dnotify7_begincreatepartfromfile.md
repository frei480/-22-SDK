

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksDocument3DNotify7 ](ksdocument3dnotify7.md) > [ksDocument3DNotify7 - события ](ksdocument3dnotify7_events.md) BeginCreatePartFromFile - Начало создания компонента в сборке (до диалога выбора имени) | Scroll [ [ [ ](ksdocument3dnotify7_beginrebuild.md "К следующему разделу")](ksdocument3dnotify7_events.md "На уровень выше")](ksdocument3dnotify7_beginchoicematerial.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3dnotify7.md)

Синтаксис:

VARIANT_BOOL BeginCreatePartFromFile (VARIANT_BOOL typeDoc, LPDISPATCH * plane);

Входные параметры:

| typeDoc | TRUE - вставить деталь, |
| --- | --- |
FALSE - вставить сборку,  
| plane | \- плоскость типа [IModelObject](imodelobject.md), на которой создается компонент. |
  
Возвращаемое значение:

| TRUE | \- установить компонент в сборку, |
| --- | --- |
| FALSE | \- установка компонента в сборку запрещена. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |