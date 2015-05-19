A little help for who try change the text

	                        BarCodeReadConfiguration bconfigread = new BarCodeReadConfiguration();
				bconfigread.CancelText = "Cancelar";
				bconfigread.FlashlightText = "Flash";

				var cancellationToken = System.Threading.CancellationToken.None;
				var result = await BarCodes.Instance.Read (bconfigread, cancellationToken);