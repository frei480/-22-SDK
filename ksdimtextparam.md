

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров размеров ](cf1713887.md) Размерная надпись (Интерфейс ksDimTextParam) | Scroll [ [ [ ](ksdimtextparam_props.md "К следующему разделу")](cf1713887.md "На уровень выше")](ksdimensionpartsparam_init.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс параметров размерной надписи.

Аналог данных параметров при использовании API экспортных функций - [DimText](structdimtext.md).

Примечание:

1\. Строки в массив ложатся в следующей последовательности:

Префикс. Если он добавлен, в bitFlag взводится признак _PREFIX,

Номинальное значение зависит от флагов _AUTONOMINAL и _NOMINALOFF.

Номинальное значение добавляется, если _AUTONOMINAL и _NOMINALOFF выключены.

Квалитет _TOLERANCE.

Верхнее и нижнее отклонения _DEVIATION и _DEVIATION_INFORM.

Единицы измерения _UNIT.

Текст после _SUFFIX.

Остальные строки это текст после.

2\. Если флаг TOLERANCE включен, то значения отклонений не устанавливаются независимо от наличия их в массиве. Они воспринимаются как информационные.

3\. Перед вызовом GetObjParam нужно установить stringFlag в 0, если нужно получить массив строк символов CHAR_STR_ARR, или в 1, если нужно получить массив текстов TEXT_LINE_ARR. Для того, чтобы добавить верхнее и нижнее отклонение, нужно рассчитать индекс с учетом включенных или выключенных флагов _PREFIX, _AUTONOMINAL, _NOMINALOFF, и TOLERANCE. Также нужно проверить, включен уже флаг _DEVIATION или нет. Если включен TOLERANCE, данный элемент нужно будет удалить.

4\. Динамический массив TEXT_LINE_ARR содержит структуру TextLineParam.

Указатель на интерфейс можно получить при помощи метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md).

Смотрите также: [KompasObject](kompasobject.md)

Подразделы:

[ksDimTextParam - свойства ](ksdimtextparam_props.md)

[ksDimTextParam - методы ](ksdimtextparam_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |