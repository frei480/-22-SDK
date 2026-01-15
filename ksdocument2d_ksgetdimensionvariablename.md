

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Параметрические переменные ](bt1744101.md) ksGetDimensionVariableName - Получить имя параметрической переменной, связанной с размером | Scroll [ [ [ ](ksdocument2d_kssetdocvariablearray.md "К следующему разделу")](bt1744101.md "На уровень выше")](ksdocument2d_ksgetdocvariablearray.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksGetDimensionVariableName](ksgetdimensionvariablename.md).

Синтаксис Automation:

BSTR ksGetDimensionVariableName (long dimObj);

Входной параметр:

| dimObj | \- указатель на размер. |
| --- | --- |
  
Возвращаемое значение:

| строка с именем переменной | \- если размеру поставлена в соответствие переменная, |
| --- | --- |
| пустая строка | \- если размеру не поставлена в соответствие переменная или в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |