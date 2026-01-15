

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IPart7 ](ipart7.md) > [IPart7 - методы ](ipart7_methods.md) ChangeObjectLinks - Заменить ссылки на объекты по всем операциям | Scroll [ [ [ ](ipart7_destroysubassembly.md "К следующему разделу")](ipart7_methods.md "На уровень выше")](ipart7_beginedit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipart7.md)

Синтаксис Automation:

BOOL ChangeObjectLinks( VARIANT SourceObjs,

VARIANT DestObjs,

BOOL RebuildAll );

Синтаксис COM:

HRESULT ChangeObjectLinks( VARIANT SourceObjs,

VARIANT DestObjs,

BOOL RebuildAll,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| SourceObjs | \- массив исходных примитивов, |
| --- | --- |
| DestObjs | \- массив новых примитивов, |
| RebuildAll | \- перестроить объекты. |
  
Метод позволяет заменить ссылки в объектах 3D модели с одних опорных примитивов на другие.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |