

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [IRequestInfo - свойства ](ksrequestinfo3d_props.md) cursorName - Имя курсора | Scroll [ [ [ ](ksrequestinfo3d_dynamicfiltering.md "К следующему разделу")](ksrequestinfo3d_props.md "На уровень выше")](ksrequestinfo3d_cursorid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrequestinfo3d.md)

Аналог данного свойства при использовании COM - методы [IRequestInfo::GetCursorName](irequestinfo_getcursorname.md) и [IRequestInfo::SetCursorNameString](irequestinfo_setcursorname.md).

Тип данных: строка

Синтаксис Automation:

| cursorName = IRequestInfo.cursorName | Получить свойство ([* ](1.md)) |
| --- | --- |
| IRequestInfo.cursorName = cursorName | Установить свойство ([* ](1.md)) |
| cursorName = IRequestInfo.GetCursorName() | Получить свойство ([**](2.md)) |
| IRequestInfo.SetCursorName(cursorName) | Установить свойство ([**](2.md)) |
  
Примечание:

Кроме стандартных констант из WINUSER.H можно использовать стандартные курсоры системы КОМПАС (ldefin2d.h):

OCR_SELECT

OCR_SNAP

OCR_DEFAULT

OCR_CATCH

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |