// индексы соответствуют реальной раздаче карт в игре 
// 1 карта (индекс = 0) сжигается
// перед флопом первая карта не раздается только потом 3 карты, терн и ривер по аналогии
// играющими картами будут карты под следующими индексами с 1 по 20, 22,23,24,26 и 28
//
//
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace PokerSimulation
{
    public partial class Form1 : Form
    {
        MatrixTableStatisticon Matrix_show = new MatrixTableStatisticon();
        Panel GameBord = new Panel();
        Panel[] PlayerBord = new Panel[10];
        PictureBox[] CardBord = new PictureBox[5];
        byte[] CardBord_index = new byte[5];
        Label[] Rang = new Label[10];
        PictureBox[,] CardPlayer = new PictureBox[10, 2];
        byte[,] CardPlayer_index = new byte[10, 2];
        public Form1()
        {
            GameBord.Location = new Point(267, 159);
            GameBord.Size = new Size(782, 399);
            GameBord.BackColor = Color.FromArgb(0, 160, 0);
            Controls.Add(GameBord);
            for (int i = 0; i < 3; i++)
            {
                if (i != 2)
                {
                    PlayerBord[i] = new Panel();
                    PlayerBord[i + 5] = new Panel();
                    PlayerBord[i].Location = new Point(6, 194 + 231 * i);
                    PlayerBord[i + 5].Location = new Point(1090, 194 + 231 * i);
                    PlayerBord[i].BackColor = Color.FromArgb(0, 0, 255);
                    PlayerBord[i + 5].BackColor = Color.FromArgb(0, 0, 255);
                    PlayerBord[i].Size = new Size(196, 152);
                    PlayerBord[i + 5].Size = new Size(196, 152);
                }
                PlayerBord[i + 2] = new Panel();
                PlayerBord[i + 7] = new Panel();
                PlayerBord[i + 2].Location = new Point(256 + 300 * i, 4);
                PlayerBord[i + 7].Location = new Point(256 + 300 * i, 590);
                PlayerBord[i + 2].BackColor = Color.FromArgb(0, 0, 255);
                PlayerBord[i + 7].BackColor = Color.FromArgb(0, 0, 255);
                PlayerBord[i + 2].Size = new Size(196, 152);
                PlayerBord[i + 7].Size = new Size(196, 152);
            }
            for (int i = 0; i < 10; i++)
            {
                CardPlayer[i, 0] = new PictureBox();
                CardPlayer[i, 1] = new PictureBox();
                Rang[i] = new Label();
                CardPlayer[i, 0].Location = new Point(6, 3);
                CardPlayer[i, 1].Location = new Point(101, 3);
                Rang[i].Location = new Point(12, 130);
                Rang[i].ForeColor = Color.FromArgb(255, 255, 255);
                CardPlayer[i, 0].BackColor = Color.FromArgb(255, 0, 0);
                CardPlayer[i, 1].BackColor = Color.FromArgb(255, 0, 0);
                CardPlayer[i, 0].Size = new Size(89, 120);
                CardPlayer[i, 1].Size = new Size(89, 120);
                PlayerBord[i].Controls.Add(CardPlayer[i, 0]);
                PlayerBord[i].Controls.Add(CardPlayer[i, 1]);
                PlayerBord[i].Controls.Add(Rang[i]);
                Controls.Add(PlayerBord[i]);
            }
            for (int i = 0; i < 5; i++)
            {
                CardBord[i] = new PictureBox();
                CardBord[i].Location = new Point(150 + 95 * i, 50);
                CardBord[i].BackColor = Color.FromArgb(255, 200, 0);
                CardBord[i].Size = new Size(89, 120);
                GameBord.Controls.Add(CardBord[i]);
            }
            InitializeComponent();
        }
        private void LoadGame()
        {
            Random CardSet = new Random();
            List<byte> Cards = new List<byte>() { };
            while (Cards.Count() < 29) // формирование играющих карт (не играют Cards[0], Cards[21], Cards[25], Cards[27], они "сжигаются" как это делается на реальной рассдаче)
            {
                byte Card = 13; // количество по номиналу
                byte Suit = 4; // количество по мастям
                byte d = 0;
                do
                {
                    Card = (byte)CardSet.Next(0, 13);
                    Suit = (byte)CardSet.Next(0, 4);
                    d = (byte)(Suit * 13 + Card);
                } while (Cards.Contains(d));
                Cards.Add(d);
            }
            for (int i = 1; i < 21; i++) // вывод изображений играющих карт на экран
            {
                CardPlayer_index[(i - 1) / 2, (i - 1) % 2] = Cards[i];
                CardPlayer[(i - 1) / 2, (i - 1) % 2].Image = DataCards.ShowCard((byte)(Cards[i] % 13), (byte)(Cards[i] / 13));
                
            }
            CardBord[0].Image = DataCards.ShowCard((byte)(Cards[22] % 13), (byte)(Cards[22] / 13)); CardBord_index[0] = Cards[22];
            CardBord[1].Image = DataCards.ShowCard((byte)(Cards[23] % 13), (byte)(Cards[23] / 13)); CardBord_index[1] = Cards[23];
            CardBord[2].Image = DataCards.ShowCard((byte)(Cards[24] % 13), (byte)(Cards[24] / 13)); CardBord_index[2] = Cards[24];
            CardBord[3].Image = DataCards.ShowCard((byte)(Cards[26] % 13), (byte)(Cards[26] / 13)); CardBord_index[3] = Cards[26];
            CardBord[4].Image = DataCards.ShowCard((byte)(Cards[28] % 13), (byte)(Cards[28] / 13)); CardBord_index[4] = Cards[28];
            byte[,] bp = new byte[10, 2];
            for (int i = 0; i < 10; i++)
                for (int j = 0; j < 2; j++)
                    bp[i, j] = Cards[i * 2 + j + 1];
            int[] IndexWinners = AnalizeData.BordAnalize(bp, new byte[] { Cards[22], Cards[23], Cards[24], Cards[26], Cards[28] }); // вывод индекса игрока, выигравшего раздачу
            for(int i = 0; i < IndexWinners.Length; i++)
            {
                PlayerBord[IndexWinners[i]].BackColor = Color.FromArgb(255, 0, 255);
            }
        }
        private void Form1_Load(object sender, EventArgs e)
        {
            AnalizeData.Load();
            LoadGame();
        }
        private void button1_Click(object sender, EventArgs e)
        {
            for (int i = 0; i < 10; i++)
            {
                PlayerBord[i].BackColor = Color.FromArgb(0, 0, 255);
            }
            AnalizeData.Load();
            LoadGame();
        }

        private void button2_Click(object sender, EventArgs e)
        {
            Matrix_show.ShowDialog();
        }
    }
}
