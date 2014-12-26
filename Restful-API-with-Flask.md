一个简单实用的构建restful API 的例子, 把代码敲了下做了下测试


+ [Designing a RESTful API with Python and Flask](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)  
+ [使用python的Flask实现一个RESTful API服务器端(翻译)](http://www.cnblogs.com/linchao/archive/2012/12/15/2819812.html)    

        ## file restapp.py
        #!flask/bin/python
        from flask import Flask, jsonify, abort, make_response,request

        app = Flask(__name__)

        tasks = [
            {
                'id': 1,
                'title': u'Buy groceries',
                'description': u'Milk, Cheese, Pizza, Fruit, Tylenol', 
                'done': False
            },
            {
                'id': 2,
                'title': u'Learn Python',
                'description': u'Need to find a good Python tutorial on the web', 
                'done': False
            }
        ]

        @app.route('/todo/api/v1.0/tasks', methods=['GET'])
        def get_tasks():
            return jsonify({'tasks': tasks})

        @app.route('/todo/api/v1.0/tasks/<int:task_id>', methods=['GET'])
        def get_task(task_id):
            task = filter(lambda t: t['id'] == task_id, tasks)
            if len(task) == 0:
                abort(404)
            return jsonify({'task': task[0]})

        @app.errorhandler(404)
        def page_not_found(e):
            return make_response(jsonify({'error': 'Not found'}), 404)

        @app.route('/todo/api/v1.0/tasks', methods=['POST'])
        def create_task():
            if not request.json or not 'title' in request.json:
                abort(400)
            task = {
                'id': tasks[-1]['id'] + 1,
                'title': request.json['title'],
                'description': request.json.get('description', ""),
                'done': False
            }
            tasks.append(task)
            return jsonify({'task': task}), 201

        if __name__ == '__main__':
            app.run(debug=True)