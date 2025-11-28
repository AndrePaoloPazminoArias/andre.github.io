using System;
using System.Collections.Generic;

public class Program
{
    static List<string> almacenamiento;

    public static void Main()
    {
        Console.WriteLine("Lector Puertos");

        // Inicializar la lista
        almacenamiento = new List<string>();

        // Llamamos a las funciones de lectura
        for (int i = 0; i < 5; i++)
        {
            LeerTemperatura();
            LeerHumedad();
        }

        // Mostrar todo lo que guardamos con unidades
        Console.WriteLine("\nDatos guardados:");
        foreach (var dato in almacenamiento)
        {
            MostrarConUnidad(dato);
        }
    }

    static void LeerTemperatura()
    {
        Console.WriteLine("Leyendo Temperatura...");
        string temp = Console.ReadLine();
        almacenamiento.Add("TEMP:" + temp);    // Guardamos en formato correcto
    }

    static void LeerHumedad()
    {
        Console.WriteLine("Leyendo Humedad...");
        string hum = Console.ReadLine();
        almacenamiento.Add("HUM:" + hum);      // Guardamos en formato correcto
    }

    static void MostrarConUnidad(string dato)
    {
        string[] partes = dato.Split(':');
        if (partes.Length != 2)
        {
            Console.WriteLine("Dato invalido: " + dato);
            return;
        }

        string tipo = partes[0];
        string valor = partes[1];
        string unidad;

        switch (tipo)
        {
            case "TEMP":
                unidad = "°C";
                break;
            case "HUM":
                unidad = "%";
                break;
            default:
                unidad = "";
                break;
        }

        Console.WriteLine($"Dato: {valor} {unidad} ({tipo})");
    }
}
