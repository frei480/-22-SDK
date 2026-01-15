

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksConvertLangStrEx2 - Конвертировать строку в соответствии с текущим словарем | Scroll [ [ [ ](kompasobject_ksconvertlangwindow.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksconvertlangstrex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании экспортных функций [ksConvertLangStrEx](ksconvertlangstrex.md).

Синтаксис Automation:

BSTR ksConvertLangStrEx2( VARIANT hInstance, long strID );

Входные параметры:

| hInstance | \- HINSTANCE модуля, в котором находится переводимая строка, |
| --- | --- |
| strID | \- идентификатор строки. |
  
Возвращаемое значение:

|  | \- переведенная строка. |
| --- | --- |
  
Примечание:

HINSTANCE библиотеки нужно передать через VARIANT, как VT_I4 в Win32 и VT_I8 в x64

Для правильного формирования _variant_t HINSTANCE нужно передавать через приведение к (LONG_PTR).

В библиотеках, использующих автоматизацию, рекомендуется использовать данную функцию вместо [KompasObject::ksConvertLangStrEx](kompasobject_ksconvertlangstrex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |