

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - методы ](ikompasdocument2d1_methods.md) AddUserFuncVariable - Создать переменную (добавить переменную в массив переменных и документ) | Scroll [ [ [ ](ikompasdocument2d1_addvariable.md "К следующему разделу")](ikompasdocument2d1_methods.md "На уровень выше")](ikompasdocument2d1_addintervalvariable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Синтаксис Automation:

LPDISPATCH AddUserFuncVariable( BSTR Name, BSTR Expression );

Синтаксис COM:

HRESULT AddUserFuncVariable( BSTR Name, BSTR Expression, IVariable7 * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс параметрической переменной [IVariable7](ivariable7.md) |
| --- | --- |
  
Входные параметры:

| Name | \- Имя новой переменной, |
| --- | --- |
| Expression | \- Выражение. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |