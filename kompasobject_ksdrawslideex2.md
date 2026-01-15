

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Методы вывода на экран ](ag91931.md) ksDrawSlideEx2 - Отрисовать указанный слайд в заданном окне | Scroll [ [ [ ](kompasobject_ksdrawslidefromfile.md "К следующему разделу")](ag91931.md "На уровень выше")](kompasobject_ksdrawslideex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Аналог данного метода при использовании API экспортных функций [ksDrawSlideEx.](ksdrawslideex.md)

Синтаксис Automation:

long ksDrawSlideEx2(long HWindow, long sldID, VARIANT hInst);

Входные параметры:

| HWindow | \- дескриптор окна, в котором нужно отрисовать BITMAP-слайд, |
| --- | --- |
| sldID | \- идентификатор BITMAP-слайда в файле ресурсов, |
| hInst | \- hInstance библиотеки, в которой расположен слайд. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Слайд должен быть описан в ресурсном файле библиотеки при помощи объекта RCDATA. HINSTANCE библиотеки нужно передать через VARIANT как VT_I4 в Win32 и VT_I8 в x64.

Для правильного формирования _variant_t HINSTANCE нужно передавать через приведение к (LONG_PTR).

В библиотеках, использующих автоматизацию, рекомендуется использовать данную функцию вместо [KompasObject::ksDrawSlideEx](kompasobject_ksdrawslideex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |