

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProcessParam ](iprocessparam.md) > [IProcessParam - свойства ](iprocessparam_props.md) ResModule - Модуль с описанием пользовательской спецпанели | Scroll [ [ [ ](iprocessparam_showcommandwindow.md "К следующему разделу")](iprocessparam_props.md "На уровень выше")](iprocessparam_propertytabs.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocessparam.md)

Тип данных:VARIANT (long или BSTR).

Синтаксис Automation:

| ResModule = iObject.ResModule | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ResModule = ResModule | Установить свойство ([* ](1.md)) |
| ResModule = iObject.GetResModule() | Получить свойство([**](2.md)) |
| iObject.SetResModule(ResModule) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ResModule(&ResModule) | Получить свойство |
| --- | --- |
| iObject->put_ResModule(ResModule) | Установить свойство |
  
Значение свойства:

HINSTANCE (тип значения long)

\- полный путь к файлу (тип значения BSTR) dll-модуля, в котором находятся все необходимые ресурсы.

Примечание:

Данное свойство позволяет установить или получить dll-модуль, в котором находится описание пользовательской спецпанели, рисунки для пользовательских кнопок (см. [IProcessParam::SpecToolbarEx](iprocessparam_spectoolbarex.md) и [IProcessParam::BmpBeginID](iprocessparam_bmpbeginid.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |