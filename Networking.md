Funciones de transporte se desplazan a espacio de usuario, impacto sobre performance via aumentos en cambio de contexto
* QUIC
* CUBIC, BBR
* CoDel
* https://intronetworks.cs.luc.edu 

NPB para unikernel rumprun

# [BBR](https://blog.apnic.net/2017/05/09/bbr-new-kid-tcp-block/)
## Reno
- En la fase de evitación de congestión la ventana crece un MSS/RTT
- Ante tres ACK repetidos reduce throughput a la mitad 
- Supone que capacidad de buffering del camino <= BW * delay del camino
   - Buffering mucho menor -> desperdicio de BW
   - Buffering mayor -> los buffers nunca se drenan
- En redes de alto BW * delay, la convergencia a throughput = BW * delay es lenta (1 MSS/RTT en alto delay implica baja tasa de crecimiento) - desperdicia BW

## CUBIC
- BIC = Binary Increase Congestion Control
- Ante pérdida BIC reduce la ventana y recuerda el valor máximo anterior
- Ante cada RTT sin pérdida la ventana crece 1/2 de la diferencia del valor actual con el valor máximo anterior
- La tasa de crecimiento por RTT está acotada por un valor fijo linearizando la curva durante los primeros momentos de crecimiento, después aplanando
- Adaptación para redes con bajo RTT -> CUBIC

![](https://blog.apnic.net/wp-content/uploads/2017/05/bbr-fig4-1.png)

- Estado de colas: 1) vacía, sin delay por tiempo de ocupación; 2) a media ocupación, inestable; 3) llena, paquetes descartados.
- Reno opera en 2, circulando entre ocupación x%-100%
- CUBIC opera en 2, porcentajes más altos
- Pero óptimo es frontera entre 1 y 2
- Alcanzable por estudio del RTT