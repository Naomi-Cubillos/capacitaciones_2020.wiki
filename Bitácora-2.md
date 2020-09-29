En el desafío de esta semana creo que lo más difícil fue configurar mi repositorio ya que al principio me daba error, pero al borrar y empezar todo de nuevo funcionó ya que el tutorial tenia el paso a paso perfectamente. Luego la parte de agregar comportamientos fue bastante simple ya que el código estaba prácticamente listo. Los comportamientos que agregue fue que el duckieboth girara a la derecha y a la izquierda, a continuación dejo el código de los comportamientos agregados:
 if key == ord('l'):
        action = np.array([0.0, 0.5])
 if key == ord('r'):
        action = np.array([0.0,-0.5])