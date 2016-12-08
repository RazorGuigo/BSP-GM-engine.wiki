Todas as Variaveis, Callbacks & Funções se encontra em "engine.pwn", você pode ler e interpretar o que está escrito, caso queira desenvolver, escreva em: "ideias.inc", deve seguir o seguinte formato para não ser excluída:

`<code>
/*--------------------------------------------------------------------------------------
Nome: Jubileu
Idade: 21 (opcional)
Level de Programação: Intermediário

Nome da ideia: Neve de natal
Descrição:
nevar na camera do player durante o mes 12, para dar um clima diferente e natalino para o server...
*/
public OnPlayerSpawn(playerid)
{
	if(Data_natal == data_comemorativa)AttachDynamicObjectToPlayer(PlayerInfo[obj_neve][playerid], playerid, 0.0, 0.0, -1.0, 0.0, 0.0, 45.0);
    return 1;
}
//----------------------------------------------------------------------------------------

//Codigo do outro contribuente...

</code>`
