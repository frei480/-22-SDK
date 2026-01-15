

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


| » Нет разделов более высокого уровня « ksGetDocVariableArray, ksSetDocVariableArray - пример использования | Scroll |
| --- | --- |
  
//получим указатель на текущий графический документ

reference doc = ksGetCurrentDocument(1); // 0 - любой документ,

// 1- только графический документ

// 2 - только спецификацию

if (doc)

{

char buf [250];

//получить массив внешних переменных документа

reference arrayVar = ksGetDocVariableArray(doc); //указатель на документ

//или вставку фрагмента

for (int i=0, count = GetArrayCount(arrayVar); i < count; i)

{

VariableParam par;

//получить текущую переменную

GetArrayItem(arrayVar, i, &par, sizeof(VariableParam));

sprintf(buf, "имя = %s\nзначение = %f\nкомментарий = %s", par.name, par.value, par.note);

Message(buf);

par.value = 100;

strcat(par.note, "!!!");

//заменить текущую переменную в массиве

SetArrayItem(arrayVar, i, &par, sizeof(VariableParam));

}

//заменить значения внешних переменных документа

ksSetDocVariableArray (doc, // указатель на документ или вставку фрагмента

arrayVar, // указатель на динамический массив VARIABLE_ARR

1); // комментарии менять

}

else

Error ("Документ должен быть графическим");

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |