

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument3D1 ](ikompasdocument3d1.md) > [IKompasDocument3D1 - методы ](ikompasdocument3d1_methods.md) AddIntervalVariable - Создать интервальную переменную (добавить переменную в массив переменных и документ) | Scroll [ [ [ ](ikompasdocument3d1_adduserfuncvariable.md "К следующему разделу")](ikompasdocument3d1_methods.md "На уровень выше")](ikompasdocument3d1_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d1.md)

Синтаксис Automation:

LPDISPATCH AddIntervalVariable( BSTR Name, double FirstValue, double SecondValue );

Синтаксис COM :

HRESULT AddIntervalVariable( BSTR Name, double FirstValue, double SecondValue, IVariable7 * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс переменной [IVariable7](ivariable7.md). |
| --- | --- |
  
Входные параметры:

| Name | \- Имя новой переменной, |
| --- | --- |
| FirstValue | \- первое граничное значение диапазона, |
| SecondValue | \- второе граничное значение диапазона. |
  
Примечание:

Для новой переменной можно получить интерфейс интервальной переменной [IIntervalVariable](iintervalvariable.md).

Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |