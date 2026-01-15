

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Методы вывода на экран ](ag91931.md) ksDrawBitmapEx - Отрисовать растровый слайд в заданном окне | Scroll [ [ [ ](kompasobject_ksdrawslide.md "К следующему разделу")](ag91931.md "На уровень выше")](kompasobject_ksdrawbitmap.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md).

Аналог данного метода при использовании API экспортных функций - [ksDrawBitmapEx](ksdrawbitmapex.md).

Синтаксис Automation:

long ksDrawBitmapEx (long HWindow, long sldID, long hInst);

Входные параметры:

| Hwindow | \- дескриптор окна, в котором нужно отрисовать BITMAP-слайд, |
| --- | --- |
| sldID | \- идентификатор BITMAP-слайда в файле ресурсов, |
| hInst | \- hInstance текущей библиотеки или NULL, если она одна. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64.

Рекомендуется использовать функцию [KompasObject::ksDrawBitmapEx2](kompasobject_ksdrawbitmapex2.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |