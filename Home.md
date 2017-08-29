Welcome to the ExcelExport wiki!

Usage:


			class Program
			{
				static void Main(string[] args)
				{
					string path = System.IO.Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().Location);

					var data = new DataTable();
					data.Columns.Add(new DataColumn("Nome"));
					data.Columns.Add(new DataColumn("Valor", typeof(double)));            
					data.Rows.Add("Cruze", 98000.55);
					data.Rows.Add("Jetta", 86000.10);
					data.Rows.Add("Civic", 105000.75);
					data.Rows.Add("Focus", 78000.90);

					byte[] bytes = ExcelExport.Exportador.Exportar(data,
						string.Concat(path, "\\", "Pasta1.xlsx"), //template é um pasta de trabalho em branco
						new[] { "Nome", "Valor" },
						new[] { "Nome", "Valor R$" });
					
					File.WriteAllBytes("C:\\users\\moises.marques\\desktop\\teste"+DateTime.Now.Millisecond+ ".xlsx", bytes);
					
				}
			}
