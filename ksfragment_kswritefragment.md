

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Фрагмент (Интерфейс ksFragment) ](ksfragment.md) > [ksFragment - методы ](ksfragment_methods.md) ksWriteFragment - Записать группу во фрагмент | Scroll [ [ [ ](ksstamp.md "К следующему разделу")](ksfragment_methods.md "На уровень выше")](ksfragment_ksreadfragmenttogroupex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfragment.md)

Аналог данного метода при использовании API экспортных функций - [WriteFragment](writefragment.md).

Синтаксис Automation:

long ksWriteFragment (long gr,

LPCTSTR fileName,

LPCTSTR comment,

double xb,

double yb);

Входные параметры:

| gr | \- указатель на группу (0 - записывается группа селектирования), |
| --- | --- |
| filename | \- имя файла фрагмента, |
| comment | \- комментарий для фрагмента, |
| xb, yb | \- координаты точки привязки. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |