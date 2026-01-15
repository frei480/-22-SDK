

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProcessInfoWindow ](iprocessinfowindow.md) > [IProcessInfoWindow - свойства ](iprocessinfowindow_props.md) CloseProcess - Закрытие процесса при закрытии окна | Scroll [ [ [ ](iprocessinfowindow_createwindow.md "К следующему разделу")](iprocessinfowindow_props.md "На уровень выше")](iprocessinfowindow_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocessinfowindow.md)

Тип данных: BOOL.

Значения свойства:

| TRUE | \- закрывать процесс, которому принадлежит окно, |
| --- | --- |
| FALSE | \- не закрывать. |
  
Синтаксис Automation:

| CloseProcess = iObject.CloseProcess; | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.CloseProcess = CloseProcess; | Установить свойство ([* ](1.md)) |
| CloseProcess = iObject.GetCloseProcess(); | Получить свойство([**](2.md)) |
| iObject.SetCloseProcess( CloseProcess ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CloseProcess( &CloseProcess ); | Получить свойство |
| --- | --- |
| iObject->put_CloseProcess( CloseProcess ); | Установить свойство |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |