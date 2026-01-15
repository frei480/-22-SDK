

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) PartCollection - Получить указатель на интерфейс динамического массива компонентов, вставленных в сборку | Scroll [ [ [ ](ksdocument3d_placefeatureafter.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_open.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

LPDISPATCH PartCollection (BOOL refresh)

Синтаксис COM:

LPPARTCOLLECTION PartCollection (BOOL refresh);

Входные параметры:

| refresh | \- TRUE - полученный массив будет заполнен компонентами данной сборки или детали, \- FALSE - полученный массив будет пустым. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива компонентов, вставленных в сборку [ksPartCollection](kspartcollection.md) или [IPartCollection](kspartcollection.md). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |