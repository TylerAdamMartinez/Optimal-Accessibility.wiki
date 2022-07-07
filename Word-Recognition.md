https://wordnetcode.princeton.edu/standoff-files/core-wordnet.txt

https://wordnet.princeton.edu/

```cpp
#include <iostream>
#include <fstream>
#include <regex>
#include <string>

std::string trim(std::string);

int main()
{
	using namespace std;
	cout << "Remove Spaces" << endl;

	string file_name = "core-wordnet.txt";
	ifstream wordnet_input_file;
	try
	{
		wordnet_input_file.open(file_name);
	}
	catch(exception& ex)
	{
		cerr << ex.what() << endl;
		cerr << "failed to open file: " << file_name << endl;
		return EXIT_FAILURE;
	}
	
	string file_stream;
	regex regex_obj("\\[[A-Za-z ]*\\]");
	smatch regex_match;

	ofstream word_bank_file;
	if(wordnet_input_file.is_open())
	{
		word_bank_file.open("word_bank_file.txt");
		while(getline(wordnet_input_file, file_stream))
		{
			if(regex_search(file_stream, regex_match, regex_obj))
			{
				cout << trim(regex_match[0]) << endl;
				word_bank_file << trim(regex_match[0]) << '\n';
			}
		}
		wordnet_input_file.close();
		word_bank_file.close();
	}	
	return EXIT_SUCCESS;
}


std::string trim(std::string str)
{
	str.pop_back();
	str.erase(str.begin());
	return str;
}

```

Use this code above to remove not needed strings. will use the result in a file that will be used to detect words