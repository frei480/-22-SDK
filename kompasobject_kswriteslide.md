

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Методы вывода на экран ](ag91931.md) ksWriteSlide - Записать выделенные объекты чертежа в формате векторного слайда КОМПАС | Scroll [ [ [ ](kompasobject_ksyesno.md "К следующему разделу")](ag91931.md "На уровень выше")](kompasobject_ksstrresult.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [WriteSlide](writeslide.md).

Синтаксис Automation:

long ksWriteSlide (BSTR fileName,

long slideId,

double x,

double y);

Входные параметры:

| filename | \- имя файла для записи, |
| --- | --- |
| slideId | \- идентификатор слайда в файле ресурсов, |
| x, y | \- координаты базовой точки. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечание :

Функция выводит выделенные объекты изображения чертежа в формат векторного слайда КОМПАС.

Документ должен быть открыт с отображением на экране.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |