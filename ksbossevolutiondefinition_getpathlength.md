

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы формообразующих операций ](int_operation.md) > [Приклеенный кинематический элемент (Интерфейсы ksBossEvolutionDefinition, IBossEvolutionDefinition) ](ksbossevolutiondefinition.md) > [IBossEvolutionDefinition - методы ](ksbossevolutiondefinition_methods.md) GetPathLength - Получить длину результирующей кривой траектории | Scroll [ [ [ ](ksbossevolutiondefinition_getsketch.md "К следующему разделу")](ksbossevolutiondefinition_methods.md "На уровень выше")](ksbossevolutiondefinition_chooseparts.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksbossevolutiondefinition.md)

Синтаксис Automation:

double GetPathLength (unsigned long bitVector);

Синтаксис COM:

double GetPathLength(unsigned long bitVector);

Входные параметры:

| bitVector | \- единицы измерения в интервале [ST_MIX_MM..ST_MIX_M]. |
| --- | --- |
  
Возвращаемое значение:

| длина результирующей кривой траектории | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

Метод работает только на уже построенной операции.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |