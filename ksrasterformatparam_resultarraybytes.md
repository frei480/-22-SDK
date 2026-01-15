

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Параметры сохранения растра (Интерфейсы ksRasterFormatParam, IRasterFormatParam) ](ksrasterformatparam.md) > [IRasterFormatParam - свойства ](ksrasterformatparam_props.md) resultArrayBytes - Результат сохранения в растр в виде массива байт | Scroll [ [ [ ](ksrasterformatparam_saveworkarea.md "К следующему разделу")](ksrasterformatparam_props.md "На уровень выше")](ksrasterformatparam_returnresultasarraybytes.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksrasterformatparam.md)

Тип данных: VARIANT

Синтаксис:

| resultArrayBytes = Object.resultArrayBytes | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.resultArrayBytes = resultArrayBytes | Установить свойство ([* ](1.md)) |
| resultArrayBytes = Object.GetResultArrayBytes() | Получить свойство ([**](2.md)) |
| Object.SetResultArrayBytes( resultArrayBytes ) | Установить свойство ([**](2.md)) |
  
Примечание:

•Для одностраничного растра возвращается массив байт VT_ARRAY | VT_UI1.

•Для многостраничного растра возвращается массив VT_ARRAY | VT_VARIANT, каждая страница добавляется отдельным элементом в массив ввиде массива байт VT_ARRAY | VT_UI1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |