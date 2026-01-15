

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


| [API интерфейсов. Версия 7](applicate.md) > [Конвертер файлов КОМПАС ](conv.md) > [Интерфейс IСonverter ](iconverter.md) > [IConverter - методы ](iconverter_methods.md) VisualEditConvertParam - Запустить визуальное редактирование параметров конвертации | Scroll [ [ [ ](iadditionconvertparameters.md "К следующему разделу")](iconverter_methods.md "На уровень выше")](iconverter_getfilter.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iconverter.md)

Синтаксис Automation:

BOOL * VisualEditConvertParam( OLE_HANDLE parentHwnd, long command );

Синтаксис COM:

HRESULT VisualEditConvertParam ([in] OLE_HANDLE parentHwnd,

[in] long command,

[out, retval] VARIANT_BOOL * val);

Входные параметры:

| parentHwnd | \- дескриптор окна родителя, |
| --- | --- |
| command | \- номер команды. |
  
Возвращаемое значение:

| TRUE | \- выход из диалога по кнопке OK, |
| --- | --- |
| FALSE | \- выход из диалога по кнопке Отмена. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |