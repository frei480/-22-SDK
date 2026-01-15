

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Сборка ](bc3308967.md) > [Интерфейс ILoadCombination ](iloadcombination.md) > [ILoadCombination - методы ](iloadcombination_methods.md) Create - Создать набор | Scroll [ [ [ ](iloadcombination_delete.md "К следующему разделу")](iloadcombination_methods.md "На уровень выше")](iloadcombination_applyex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iloadcombination.md)

Синтаксис Automation:

long Create( LPCTSTR combinationName )

Синтаксис COM:

HRESULT Create([in] BSTR combinationName, [out, retval] long * result );

Входные параметры:

| combinationName | \- имя набора. |
| --- | --- |
  
Возвращаемое значение:

| индекс набора в массиве наборов | \- в случае успеха, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание:

1\. Метод позволяет создать пользовательский набор с заданным именем.

2\. В набор сохраняется текущее состояние дерева построения. То есть предварительно нужно отдельно пройтись по вставкам компонентов и выполнить команды Выгрузить или Загрузить компонент.

3\. Набор не становится автоматически текущим.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |