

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление библиотек типа Converter ](cr95008.md) > [Интерфейс IKompasConverter ](ikompasconverter.md) > [IKompasConverter - свойства ](ikompasconverter_props.md) CanUnloadLibrary - Разрешение на выгрузку библиотеки из памяти | Scroll [ [ [ ](ikompasconverter_converterparameters.md "К следующему разделу")](ikompasconverter_props.md "На уровень выше")](ikompasconverter_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasconverter.md)

Тип данных:BOOL.

Значения свойства:

| TRUE | \- библиотеку можно выгружать из памяти, |
| --- | --- |
| FALSE | \- библиотеку нельзя выгружать из памяти. |
  
Синтаксис Automation:

| CanUnloadLibrary = iObject.CanUnloadLibrary | Получить свойство ([* ](1.md))1 |
| --- | --- |
| CanUnloadLibrary = iObject.GetCanUnloadLibrary( ) | Получить свойство ([**](2.md))2 |
  
Синтаксис COM:

| iObject->get_CanUnloadLibrary ( &CanUnloadLibrary ) | Получить свойство. |
| --- | --- |
  
Примечание:

Если внутренний интерфейс параметров захвачен другими пользователями, то библиотеку нельзя выгружать из памяти до тех пор, пока он не освободится. Так как в системе КОМПАС предусмотрена автоматическая выгрузка библиотек, то перед выгрузкой будет вызвана эта функция и библиотека будет выгружена, только если она вернет TRUE.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |