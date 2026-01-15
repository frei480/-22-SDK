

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Методы вывода на экран ](ag91931.md) ksDrawSlideEx - Отрисовать указанный слайд в заданном окне | Scroll [ [ [ ](kompasobject_ksdrawslideex2.md "К следующему разделу")](ag91931.md "На уровень выше")](kompasobject_ksdrawslide.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Аналог данного метода при использовании API экспортных функций - [ksDrawSlideEx](ksdrawslideex.md).

Синтаксис Automation:

long ksDrawSlideEx (long HWindow,

long slideId,

long hInst);

Входные параметры:

| HWindow | \- дескриптор окна, |
| --- | --- |
| slideId | \- идентификатор слайда, |
| hInst | \- hInstance текущей библиотеки или NULL, если она одна. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

Слайд должен быть описан в ресурсном файле библиотеки при помощи объекта RCDATA.

Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64. Рекомендуется использовать функцию [KompasObject::ksDrawSlideEx2](kompasobject_ksdrawslideex2.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |