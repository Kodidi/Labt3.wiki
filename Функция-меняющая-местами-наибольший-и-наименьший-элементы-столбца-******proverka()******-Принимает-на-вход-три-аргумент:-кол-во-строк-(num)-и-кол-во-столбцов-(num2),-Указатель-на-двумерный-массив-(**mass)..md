``` haxe
void proverka( int num, int num2, bool &Flag, int** mass )
{
    system("cls");

    while( true )
    {
        if ( mass != NULL )
        {
            int mn = 0, mx = 0, i1, j1, i2, j2;

            for( int j = 0; j < num2; j ++ )
            {
                mn = mass[0][j];
                mx = mass[0][j];
                i1 = 0;
                j1 = j;
                i2 = 0;
                j2 = j;

                for( int i = 0; i < num; i ++ )
                {

                    if ( mass[i][j] > mx )
                        {
                            mx = mass[i][j];
                            i1 = i;
                            j1 = j;
                        }
                    else if ( mass[i][j] < mn )
                    {
                        mn = mass[i][j];
                        i2 = i;
                        j2 = j;
                    }

                }

                mass[i2][j2] = mx;
                mass[i1][j1] = mn;
            }
            break;
        }
        else
        {

            printf("Массив не заполнен\n");

            Flag = true;

            system("pause");

            break;
        }
    }
        return;
}
