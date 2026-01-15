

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Фрагмент (Интерфейс ksFragment) ](ksfragment.md) > [ksFragment - методы ](ksfragment_methods.md) ksInsertFragmentEx - Вставить фрагмент в документ | Scroll [ [ [ ](ksfragment_kslocalfragmentdefinition.md "К следующему разделу")](ksfragment_methods.md "На уровень выше")](ksfragment_ksinsertfragment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfragment.md)

Аналог данного метода при использовании API экспортных функций - [ksInsertFragmentEx](ksinsertfragmentex.md).

Синтаксис Automation:

long ksInsertFragmentEx (long p,

BOOL curentLayer,

LPDISPATCH par,

BOOL scaleProjLinesSize);

Входные параметры:

| p | \- указатель на фрагмент, |
| --- | --- |
| curentLayer | \- тип размещения объектов фрагмента по слоям: 0 - на "свои" слои, 1- на текущий слой, |
| par | \- указатель на интерфейс [ksPlacementParam](ksplacementparam.md), |
| scaleProjLinesSize | \- признак масштабирования длины выносных линий размеров: TRUE - выносные линии масштабируются, FALSE - выносные линии не масштабируются. |
  
Возвращаемое значение:

| указатель на вставку фрагмента | \- в случае успешного завершения, |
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