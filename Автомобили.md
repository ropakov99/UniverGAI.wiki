Сервис "Автомобили" : регистрация автомобилей, их владельцев, выписанных доверенностей, их состояния, не находятся ли в угоне, фиксация покупки-продажи автомобилей и уплаты гос. пошлин при оформлении документов

# Endpoints
GET http://localhost:8000/api/ - The default basic root view for DefaultRouter

GET http://localhost:8000/api/car/ - List of Car

GET http://localhost:8000/api/car/1/ - Car by id

Delete http://localhost:8000/api/car/1/ - Delete Car

Put http://localhost:8000/api/car/1/ - Update Car

Post http://localhost:8000/api/car/ - Add Car