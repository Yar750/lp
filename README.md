# lp

```cpp

#include <iostream>
#include <string>

using namespace std;

template <class T>
class Vec {
    T* arr;
    int n;
public:
    Vec() { arr = nullptr; n = 0; }

    Vec(int sz) {
        n = sz;
        arr = new T[n];
    }

    Vec(const Vec& other) {
        n = other.n;
        arr = new T[n];
        for (int i = 0; i < n; i++) arr[i] = other.arr[i];
    }

    ~Vec() { delete[] arr; }

    int getN() const { return n; }

    T& operator[](int i) { return arr[i]; }
    const T& operator[](int i) const { return arr[i]; }

    friend istream& operator>>(istream& in, Vec& v) {
        for (int i = 0; i < v.n; i++) in >> v.arr[i];
        return in;
    }

    friend ostream& operator<<(ostream& out, const Vec& v) {
        out << "(";
        for (int i = 0; i < v.n; i++) {
            out << v.arr[i];
            if (i != v.n - 1) out << "; ";
        }
        out << ")";
        return out;
    }

    Vec operator+(const Vec& v) const {
        Vec res(n);
        for (int i = 0; i < n; i++) res.arr[i] = arr[i] + v.arr[i];
        return res;
    }

    Vec operator-(const Vec& v) const {
        Vec res(n);
        for (int i = 0; i < n; i++) res.arr[i] = arr[i] - v.arr[i];
        return res;
    }

    T operator*(const Vec& v) const {
        T s = 0;
        for (int i = 0; i < n; i++) s = s + arr[i] * v.arr[i];
        return s;
    }
};

template <>
class Vec<string> {
    string* arr;
    int n;
public:
    Vec() { arr = nullptr; n = 0; }

    Vec(int sz) {
        n = sz;
        arr = new string[n];
    }

    Vec(const Vec& other) {
        n = other.n;
        arr = new string[n];
        for (int i = 0; i < n; i++) arr[i] = other.arr[i];
    }

    ~Vec() { delete[] arr; }

    int getN() const { return n; }

    string& operator[](int i) { return arr[i]; }

    friend istream& operator>>(istream& in, Vec& v) {
        for (int i = 0; i < v.n; i++) in >> v.arr[i];
        return in;
    }

    friend ostream& operator<<(ostream& out, const Vec& v) {
        out << "[";
        for (int i = 0; i < v.n; i++) {
            out << v.arr[i];
            if (i != v.n - 1) out << " | ";
        }
        out << "]";
        return out;
    }

    Vec operator+(const Vec& v) const {
        Vec res(n);
        for (int i = 0; i < n; i++) res.arr[i] = arr[i] + v.arr[i];
        return res;
    }

    Vec operator-(const Vec& v) const {
        cout << "(!) minus for strings is not supported\n";
        return *this;
    }

    string operator*(const Vec& v) const {
        string out = "";
        for (int i = 0; i < n; i++) out += arr[i] + v.arr[i] + " ";
        return out;
    }
};

int main() {
    setlocale(LC_ALL, "rus");

    Vec<int> a(3), b(3);
    cout << "int a: "; cin >> a;
    cout << "int b: "; cin >> b;
    cout << "a = " << a << endl;
    cout << "b = " << b << endl;
    cout << "a + b = " << a + b << endl;
    cout << "a - b = " << a - b << endl;
    cout << "a * b = " << a * b << endl;
    cout << endl;

    Vec<double> c(2), d(2);
    cout << "double c: "; cin >> c;
    cout << "double d: "; cin >> d;
    cout << "c = " << c << endl;
    cout << "c + d = " << c + d << endl;
    cout << "c * d = " << c * d << endl;
    cout << endl;

    Vec<char> e(3), f(3);
    cout << "char e: "; cin >> e;
    cout << "char f: "; cin >> f;
    cout << "e = " << e << endl;
    cout << "e + f = " << e + f << endl;
    cout << endl;

    Vec<string> g(2), h(2);
    cout << "string g: "; cin >> g;
    cout << "string h: "; cin >> h;
    cout << "g = " << g << endl;
    cout << "h = " << h << endl;
    cout << "g + h = " << g + h << endl;
    cout << "g * h = " << g * h << endl;

    return 0;
}
```


<img width="311" height="532" alt="image" src="https://github.com/user-attachments/assets/f2826299-d66f-4901-a085-fa03d6896ed5" />
