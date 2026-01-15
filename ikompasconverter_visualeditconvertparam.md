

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление библиотек типа Converter ](cr95008.md) > [Интерфейс IKompasConverter ](ikompasconverter.md) > [IKompasConverter - свойства ](ikompasconverter_props.md) VIisualEditConvertParam - Запустить визуальное редактирование параметров конвертации | Scroll [ [ [ ](applicate.md "К следующему разделу")](ikompasconverter_props.md "На уровень выше")](ikompasconverter_convert.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasconverter.md)

Синтаксис Automation:

BOOL * VisualEditConvertParam ( OLE_HANDLE parentHwnd, long command );

Синтаксис COM:

HRESULT VisualEditConvertParam ( [in] OLE_HANDLE parentHwnd,

[in] long command,

[out, retval] VARIANT_BOOL * val );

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