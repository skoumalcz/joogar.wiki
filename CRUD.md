TODO - how to create, update and delete stuff

Cursors are Iterable! This works:

        JoogarCursor<Car> cursor = JoogarRecord.findAll(Car.class);

        for (Car c : cursor) {
            Log.i(TAG, c.getName());
        }