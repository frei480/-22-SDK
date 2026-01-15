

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Сборка ](bc3308967.md) > [Интерфейс ILoadCombination ](iloadcombination.md) > [ILoadCombination - свойства ](iloadcombination_props.md) LoadCombinations - Массив наборов | Scroll [ [ [ ](iloadcombination_protectedflags.md "К следующему разделу")](iloadcombination_props.md "На уровень выше")](iloadcombination_currentindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iloadcombination.md)

Тип данных: VARIANT - массив наборов в виде массива SAFEARRAY BSTR - (VT_ARRAY | VT_BSTR)

Синтаксис Automation:

| LoadCombinations = iObject.LoadCombinations | Получить свойство ([* ](1.md)) |
| --- | --- |
| LoadCombinations = iObject.GetLoadCombinations() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_LoadCombinations ( &LoadCombinations) | Получить свойство ([* ](1.md)) |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получить массив наборов документа.

2\. У сборки 3D есть три умолчательных набора, индексы которых соответствуют перечислению [ksLoadStateEnum.](ksloadstateenum.md):

| Полная | 0 | \- полная загрузка, |
| --- | --- | --- |
| Пустая | 1 | \- все компоненты не загружены, |
| Упрощенная | 2 | \- все компоненты загружены частично. |
  
Кроме этого могут быть еще и пользовательские наборы.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |