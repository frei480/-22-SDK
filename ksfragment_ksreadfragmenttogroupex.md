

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Фрагмент (Интерфейс ksFragment) ](ksfragment.md) > [ksFragment - методы ](ksfragment_methods.md) ksReadFragmentToGroupEx - Вставить фрагмент россыпью во временную группу | Scroll [ [ [ ](ksfragment_kswritefragment.md "К следующему разделу")](ksfragment_methods.md "На уровень выше")](ksfragment_ksreadfragmenttogroup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfragment.md)

Аналог данного метода при использовании API экспортных функций - [ksReadFragmentToGroupEx](ksreadfragmenttogroupex.md).

Синтаксис Automation:

long ksReadFragmentToGroup (LPCTSTR fileName,

BOOL curentLayer,

LPDISPATCH par

BOOL scaleProjLinesSize);

Входные параметры:

| fileName | \- имя фрагмента, |
| --- | --- |
| curentLayer | \- тип размещения объектов фрагмента по слоям: 0 - на "свои" слои, 1- на текущий слой, |
| par | \- указатель на интерфейс [ksPlacementParam](ksplacementparam.md), |
| scaleProjLinesSize | \- признак масштабирования длины выносных линий размеров: TRUE - выносные линии масштабируются, FALSE - выносные линии не масштабируются. |
  
Возвращаемое значение:

| указатель на временную группу | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Допускается задание имени файла следующего вида: "c:\gr\lib1.lfr|детали|литье|фланец",

где

c:\gr\lib1.lfr - имя файла библиотеки фрагментов,

|детали|литье| - разделы, подразделы внутри библиотеки фрагментов,

фланец - имя фрагмента.

В этом случае фрагмент берется из библиотеки фрагментов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |