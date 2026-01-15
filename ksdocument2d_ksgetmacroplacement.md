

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Составные объекты ](bt1730612.md) ksGetMacroPlacement - Получить точку привязки и угол поворота - систему координат макроэлемента | Scroll [ [ [ ](ksdocument2d_ksgetmacroplacementex.md "К следующему разделу")](bt1730612.md "На уровень выше")](ksdocument2d_ksgetmacroparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [GetMacroPlacement](getmacroplacement.md).

Синтаксис Automation:

long ksGetMacroPlacement (long macro,

double* x,

double* y,

double* angl);

Входной параметр:

| macro | \- указатель на макроэлемент (0 - редактируемый макроэлемент). |
| --- | --- |
  
Выходные параметры:

| x, y | \- координаты точки привязки, |
| --- | --- |
| angl | \- угол поворота от оси OX против часовой стрелки (в градусах). |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи, |
| -1 | \- у макроэлемента нет СК (не вызывалась функция [ksDocument2D::ksSetMacroPlacement](ksdocument2d_kssetmacroplacement.md)). |
  
Смотрите также:

Функция [ksDocument2D::ksSetMacroPlacement](ksdocument2d_kssetmacroplacement.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |