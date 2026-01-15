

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


| » Нет разделов более высокого уровня « DeleteAttrType - Пример использования | Scroll |
| --- | --- |
  
void DeleteAttrType_Example (void)

{

double numb;

int j;

char nameFile[128];

char password[11];

//запросить имя библиотеки

if (!ChoiceFile("tip", NULL, nameFile, 128))

nameFile[0]='\0'; //будем искать в документе

do

{

j = ReadDouble (" номер типа атрибута", 1000.,0, 1e12,&numb);

if (j)

{

j = ReadString (" пароль типа атрибута", password, 10);

if (j)

{

if (!DeleteAttrType (numb, nameFile, password))

MessageBoxResult(); // проверяем результат работы функции

}

}

}

while (j);

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |